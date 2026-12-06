---
title: Under Recovery
description: Based on a part of the firmware source code we found, we believe this prototype may have a secret recovery mode. Can you acces it?
imgSrc: "@assets/images/writeups/tudctf26/tudctf.png"
imgAlt: Favicon of the TU Delft CTF 2026 website
---
Based on a part of the firmware source code we found, we believe this prototype may have a secret recovery mode. Can you access it?

For this challenge, we were provided with a single file `firmware_snippet.c` with the following content:
```c
#define CMD_BUF_SIZE 128

struct __attribute__((packed)) {
    char cmd[CMD_BUF_SIZE];
    volatile unsigned int disable_recovery_mode;
} shell = {
    .cmd = {0},
    .disable_recovery_mode = 1,
};

bool command(const char *target) {
    const char* input = shell.cmd;
    while (*target) {
        if (!*input ||
            tolower((unsigned char)*input) !=
            tolower((unsigned char)*target))
            return false;

        input++;
        target++;
    }

    return true;
}

static void wait_for_back(const char *prompt) {
    printf("\nAvailable commands:\n"
           "   back      Return to the command console\n");
    while (true) {
        char *line = readline_prompt(prompt);
        if (line == NULL) {
            return;
        }
        bool done = strcmp(line, "back") == 0 || strcmp(line, "exit") == 0;
        readline_free(line);
        if (done) {
            return;
        }
        printf("Unknown command. Available: back.\n");
    }
}

bool menu() {
    ESP_ERROR_CHECK(hardware_call(reload_default_program, NULL));
    bool redraw_console = false;
    memset(shell.cmd, 0, strlen(shell.cmd));
    while(true){
        if(redraw_console){
            ESP_ERROR_CHECK(hardware_call(reload_default_program, NULL));
            terminal_show_console();
            redraw_console = false;
        }
        printf("$ ");
        fflush(stdout);
        const char *line = readline();
        memcpy(shell.cmd, line, sizeof(shell.cmd));

        if(command("settings")){
            terminal_enter_mode("SETTINGS / ACCESS CONTROL");
            ESP_ERROR_CHECK(leds_run_effect());
            settings();
            redraw_console = true;
        } else if(command("pwr")){
            terminal_enter_mode("POWER ANALYSIS");
            ESP_ERROR_CHECK(leds_run_effect());
            power();
            redraw_console = true;
        } else if(command("spi")){
            terminal_enter_mode("SPI DEBUGGER");
            ESP_ERROR_CHECK(leds_run_effect());
            esp_err_t error = spi_manual();
            if(error != ESP_OK){
                printf("SPI debugger stopped: %s\n", esp_err_to_name(error));
                wait_for_back("spi> ");
            }
            redraw_console = true;
        } else if(command("programs")){
            terminal_enter_mode("COPROCESSOR PROGRAMS");
            ESP_ERROR_CHECK(leds_run_effect());
            programs();
            redraw_console = true;
        } else if(command("airstore")) {
            airstore();
        } else if(command("rec")){
            if(shell.disable_recovery_mode){
                printf("Error: recovery mode is not enabled\n");
                continue;
            }
            terminal_enter_mode("RECOVERY MODE");
            ESP_ERROR_CHECK(leds_run_effect());
            uint8_t flag[flags[FLAG_RECOVERY_MODE].length+1];
            get_flag(flag, sizeof flag, FLAG_RECOVERY_MODE);
            printf( "# RECOVERY MODE UNAVAILABLE\n"
                    "# Recovery mode is not implemented in this firmware revision\n"
                    "%s\n", flag);
            wait_for_back("recovery> ");
            redraw_console = true;
        } else if(command("spy")){
            terminal_enter_mode("UNIVERSAL SPY BUS");
            ESP_ERROR_CHECK(leds_run_effect());
            universal_spy_bus_run();
            redraw_console = true;
        } else if(command("scan")){
            terminal_enter_mode("BIOMETRIC SCAN");
            ESP_ERROR_CHECK(leds_run_effect());
            motion_challenge_run();
            redraw_console = true;
        } else if(command("help")){
            ESP_ERROR_CHECK(leds_run_effect());
            printf( "Secure Personal Identification & Entry System - available commands:\n"
                    "   settings            Change board settings (requires authentication)\n"
                    "   programs            Upload & run coprocessor programs\n"
                    "   airstore            Enable prototype wireless secret store\n"
                    "   scan                Accelerometer biometric scan\n"
                    "   spy                 Universal Spy Bus\n"
                    "Commands available during prototyping:\n"
                    "   rst                 resets the board\n"
                    "   pwr                 power analysis & acceptance testing\n"
                    "   spi                 SPI communication debugger\n"
                );
            if(!shell.disable_recovery_mode){
                printf( "Recovery mode commands:\n"
                        "   rec                 Drop to a recovery shell\n");
            }
        } else if(command("rst")){
            ESP_ERROR_CHECK(leds_run_effect());
            return true;
        } else if(command("exit")){
            ESP_ERROR_CHECK(leds_run_effect());
            return false;
        } else {
            printf("%s: command not found. Use `help` for help.\n", shell.cmd);
        }
    }
}
```

At the start of this file, we find the struct `shell`, containing a char array `cmd` with length `CMD_BUF_SIZE` (128 in this case) and an unsigned integer `disable_recovery_mode`. This struct has the `packed` attribute, which is a [GCC attribute](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Packed-Structures.html) that tells the compiler to lay a struct out without gaps. This means that `disable_recovery_mode` will always come exactly `CMD_BUF_SIZE` bytes after `cmd`. The variable `disable_recovery_mode` is also marked as [volatile](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/volatile.html), which tells the compiler that a variable's value may unexpectedly change outside of the normal flow of execution. This is important in the case of this challenge, because this variable is never explicitly reassigned and any related if-statements could be optimized away were it not for the `volatile` qualifier.

The `menu` function contains the main execution loop for the device's main menu. Here, we can find the logic related to the recovery mode mentioned in the challenge description. The command `rec` is normally inaccessible, printing the message "Error: recovery mode is not enabled" as long as `shell.disable_recovery_mode` is equal to any non-zero value. When `shell.disable_recovery_mode` becomes equal to zero, the `help` command will also start listing `rec`.

The `shell` struct is modified at two points. Once before any user input can be processed with `memset(shell.cmd, 0, strlen(shell.cmd));`, and once in the main loop with `memcpy(shell.cmd, line, sizeof(shell.cmd));`.

The second instance does not directly allow us to override `shell.disable_recovery_mode`, as it uses `sizeof(shell.cmd)` to determine the amount of bytes to copy, which will always be equal to the exact length of `shell.cmd`. The closest it will allow us to write is the byte directly before `shell.disable_recovery_mode`.

The first instance uses `strlen` to determine how many bytes of `shell.cmd` need to be set to 0. `strlen` determines the length of a string by incrementing a counter until it encounters a byte with the value of 0. This could theoretically override `shell.disable_recovery_mode` if `shell.cmd` is completely filled with non-zero bytes, because it would then continue counting past `shell.cmd` and into `shell.disable_recovery_mode`. This means that we need to find a way to fill `shell.cmd` and then reinitialize the menu.

Taking a look at the function `bool command(const char *target)`, we find that instead of using a standard method of comparing 2 strings, like `strcmp`, it compares `shell.cmd` with `target` byte-for-byte and returns true immediately after the last byte of `target` was matched. This means that only the start of `shell.cmd` needs to match a valid command, and the rest can be anything else.

We also have the `rst` command, which claims to reset the board. However, the only concrete logic we can see is that it returns `true`. Since we are not in the main function, it is very much possible that instead of fully resetting the board just invokes `menu` again, thus not clearing its memory.

Combining all of this, we have a possible attack vector by entering a command that's at least 128 bytes long, where the first three characters form the string "rst" and the other 125 bytes are non-zero. We can generate such a command using the Python one-liner `print("rst" + 'A' * 125)`.

Entering this command into the terminal indeed resets the device, and running `help` now also lists the command `rec`.

```
$ rstAAAAAAAAAAAAAAAA<SNIP>

<SNIP>

$ help
Secure Personal Identification & Entry System - available commands:
   settings            Change board settings (requires authentication)
   programs            Upload & run coprocessor programs
   airstore            Enable prototype wireless secret store
   scan                Accelerometer biometric scan
   spy                 Universal Spy Bus
Commands available during prototyping:
   rst                 resets the board
   pwr                 power analysis & acceptance testing
   spi                 SPI communication debugger
Recovery mode commands:
   rec                 Drop to a recovery shell
```

Invoking this command then reveals the flag `TUDCTF{sh0ut0ut_t0_th3_3mb3dd3d_d3v3l0p3rs_k33p1ng_buff3r_0v3rfl0ws_4l1v3}`.

```
$ rec
# RECOVERY MODE UNAVAILABLE
# Recovery mode is not implemented in this firmware revision
TUDCTF{sh0ut0ut_t0_th3_3mb3dd3d_d3v3l0p3rs_k33p1ng_buff3r_0v3rfl0ws_4l1v3}

Available commands:
   back      Return to the command console
recovery>
```
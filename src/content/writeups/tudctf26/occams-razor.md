---
title: Occam's Razor
description: Security is just overthinking everything. We didn't overthink this program. It just checks if you supply the correct flag or not. In the simplest way possible. You shouldn't overthink how it works.
imgSrc: "@assets/images/writeups/tudctf26/tudctf.png"
imgAlt: Favicon of the TU Delft CTF 2026 website
---
Security is just overthinking everything. We didn't overthink this program. It just checks if you supply the correct flag or not. In the simplest way possible. You shouldn't overthink how it works.

[Occam's Razor](https://en.wikipedia.org/wiki/Occam's_razor) refers to a problem-solving principle which, in essence, states that the simplest explanation is usually the best.

Opening the provided file `razor` in Binary Ninja, we get a relatively simple `main` function. It asks the user for the flag, replaces a trailing newline with a null-terminator and then uses `strcmp` on a constant named `FLAG` and the user input. If these strings matches the program prints "Nuh uh.". Otherwise, the program prints "Congrats!".

![A screenshot of Binary Ninja showing the afformentioned main function](@assets/images/writeups/tudctf26/occams-razor/main.png)

Double clicking on the `FLAG` variable, we are brought to the `.data` section, where we can read the flag `TUDCTF{cR3ativ1ty_l3ft_m3_n0_Ide4_what_FL4G_w0uld_b3_c00l}` in plaintext.

![A screenshot of Binary Ninja showing the .data section, including the full flag](@assets/images/writeups/tudctf26/occams-razor/flag.png)

In fact, this flag can also be acquired by running `strings` and then using `grep` to find the start of a flag. `strings razor | grep TUDCTF`
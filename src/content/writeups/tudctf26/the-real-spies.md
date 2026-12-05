---
title: The Real Spies
description: I SWEAR BIRDS ARE NOT REAL! JUST LOOK DOCTOR!
imgSrc: "@assets/images/writeups/tudctf26/tudctf.png"
imgAlt: Favicon of the TU Delft CTF 2026 website
---
I SWEAR BIRDS ARE NOT REAL! JUST LOOK DOCTOR!

Model credit: [RafalCzyzewski on Thingiverse](https://www.thingiverse.com/thing:7131942/files)

For this challenge, the only file we are provided with is `vogel.obj`. This is a model of a bird as we all know they are, as opposed to what we can see. Government drones with a camera in their chest.

x   

Visually inspecting this model, nothing of use can be found. However, `.obj` files are in essence just text files. Opening this file in a text editor, we get the following:
```
# Blender 5.2.0 LTS
# www.blender.org
mtllib vogel.mtl
o SpionageVogel
v 1.320435 0.431200 -0.231344
v 1.301934 0.424300 -0.208444
v 1.159935 0.476200 -0.243444
v -2.357266 3.971000 -0.019444
v -2.350966 3.978400 -0.019444
v -2.354266 3.975200 -0.028344
v -2.350866 3.978501 -0.019444
v -2.346066 3.986700 -0.019444
v -1.547266 2.811300 -0.661744
v -1.499666 2.737200 -0.711444
v -1.517766 2.730600 -0.702244
v -2.541666 3.770300 -0.019444
v -2.532466 3.778900 -0.026444
v -2.540166 3.768200 -0.019444
v -2.535466 3.772300 -0.019444
v 1.320334 0.431200 0.192356
v 1.159935 0.476100 0.204356
v 1.302034 0.424300 0.169456
v -2.354266 3.975200 -0.010644
v -1.547266 2.811300 0.622756
v -1.517766 2.730600 0.663256
v -1.499766 2.737200 0.672456
v -2.532466 3.778900 -0.012544
v 1.176034 1.904100 -0.433544
v 1.173334 1.914100 -0.412344
v 1.219434 1.881900 -0.394644
v 1.176034 1.904100 0.394556
v 1.219434 1.881900 0.355656
v 1.173334 1.914100 0.373356
v -0.930966 1.965700 1.049556
v -1.013066 2.029500 1.029056
v -1.017766 1.991300 1.026656
v 1.229334 1.068300 0.759356
v 1.206535 1.083900 0.772556
# 01111101
v 1.190234 1.070900 0.774856
v -0.930966 1.965700 -1.088544
v -1.017766 1.991300 -1.065644
v -1.013066 2.029500 -1.068044
v 1.229334 1.068300 -0.798344
```

Most of this is as we would expect from a regular obj file. However, there is the line `# 01111101`. This is a binary number, which decodes to the ascii character `}`. We can collect all these comments into a single file:
```
# 01111101
# 01110010
# 00110000
# 00110111
# 01100011
# 00110000
# 01100100
# 01011111
# 01100100
# 00110001
# 00110000
# 01101110
# 00110100
# 01110010
# 00110100
# 01110000
# 01011111
# 00110111
# 00110000
# 01101110
# 01011111
# 01101101
# 00110100
# 01011111
# 00110001
# 01111011
# 01000110
# 01010100
# 01000011
# 01000100
# 01010101
# 01010100
```

Decoding these in order gives us the string `}r07c0d_d10n4r4p_70n_m4_1{FTCDUT`, which we can then reverse for the final flag `TUDCTF{1_4m_n07_p4r4n01d_d0c70r}`.

A final solution would be as follows:

```py
with open("vogel.obj", "rt") as f:

    # Discard the first 2 lines. These contain comments that
    f.readline()
    f.readline()

    list = []
    for line in f.readlines():
        if "#" in line:
            list.append(chr(int(line.replace("# ", ""), 2)))

    print(''.join(reversed(list)))
```
# Overview

Command 0x40 is a very versatile command that can make the Cricut move or cut to an absolute position. Four of them can also make the Cricut cut a curve. These commands are encrypted and each type of move/cut seems to use a different key.

## Units

* Unit appears to use fixed point units with between 400 and 405 ticks per inch.
* Resolution may be 404 x 400 dpi (roller x stylus).

## Encryption

* XXTEA. Reference implementation from wikipedia works fine.
* Each command has its own keyset( TEAs require 4x32bit word keys )
* A separate key may be used to sign information headed back to the PC
* There is one word of random noise in the encrypted data, this makes sure that it is unlikely two commands sent to the same position will have the same output to the cricut. The random noise must be between 10000 and 32767.
* It has become apparent that the command is not embedded in the ciphertext, but instead the command is found by decrypting the 12 byte sentence, with every key, until a result is found with valid arguments( noise > 10000, x < 10000, y < 10000 )
    * The x and y constraint combined with the 404 steps per inch would create a maximum working surface of 24.75"x24.75". In other words no banners larger than 24". Although modified or custom firmware could change this constraint.

|Key| Action                                               |
|---|------------------------------------------------------|
|0  | Cut Line                                             |
|1  | Cut Curve (one Curve is made of 4 of these)          |
|2  | Move to these coordinates (X,Y)                      |
|3  | Lower stylus and cut line to these coordinates (X,Y) |
|4  | Raise stylus and cut line                            |
|5  | Lower stylus and cut curve (4-command set)           |
|6  | Raise stylus and cut curve (4-command set)           |
|7  | Used for communicating back to PC                    |

```
KEY0 - 0x272D6C37, 0x342A6173, 0x3663255B, 0x2B265A4D
KEY1 - 0x7D316E22, 0x4A4A7133, 0x5A3C5C5F, 0x78613A61
KEY2 - 0x47302A23, 0x5D31482F, 0x3B257A61, 0x3671382F
KEY3 - 0x303F6863, 0x71646D30, 0x4769457B, 0x6D342569
KEY4 - 0x45356650, 0x3A386D69, 0x575A7037, 0x335F357D
KEY5 - 0x343A2148, 0x614F3925, 0x753F6953, 0x47463626
KEY6 - 0x3F62626D, 0x7E555F44, 0x7E29425A, 0x52246268
KEY7 - 0x47302A23, 0x342A6173, 0x4769457B, 0x335F357D
```

Commands 3-6 appear to be used to ensure a smoother cut. Using commands 3/4 or 5/6 for the first and last line/curve of a path, with the final segment being a duplicate of the first, a complete cut should leave no attached corners.
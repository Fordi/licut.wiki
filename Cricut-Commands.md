# Table of Commands

|      Command        | Code | First Generation Supported | Second Generation Supported |
|:-------------------:|:----:|:--------------------------:|:---------------------------:|
|     [Mat Bounds]    |  11  |              Y             |              Y              |
|  [Firmware version] |  12  |              Y             |              Y              |
|   [Status Request]  |  14  |              Y             |              Y              |
|   [Cartridge Name]  |  18  |              Y             |              N              |
| [Start Transaction] |  21  |              Y             |              N              |
|  [Stop Transaction] |  22  |              Y             |              N              |
|  [Unknown Command]  |  81  |              Y             |              N              |
|    [Move Command]   |  40  |              Y             |              N              |
| [Size Only Command] |      |              N             |              Y              |

# General Command Concepts

Cricut Commands send the number of characters to expect then follow it with either a command or encrypted data or sometimes both.

```
Send: 04 11 00 00 00
```

The above example sends the number 4 so that the Cricut knows how many bytes to expect. This first byte is not included in the expected byte count. These values are in Hexadecimal, so the maximum number of bytes that can be sent in this format is 256 or 0xFF. The next byte '11' is the standard command for a [Mat Bounds] request. The additional 00 bytes are sent to meet the requirements of the byte count.

Some commands could be shortened:

```
Send: 01 11
```

**This technique should not be considered reliable, the standard is a four byte command**. All bytes following the size are byte swapped for Big Endian vs. Little Endian at the value break. This can be very confusing so the examples are as follows.

```
Data portion of a 0x40 Move Command: 23 48 00 00 4A 02 00 00 7B 01 00 00 (before Encryption)

The First four bytes are swapped from 00 00 48 23 and 00 00 02 4A and 00 00 01 7B.
Reversing the byte Array doesn't work, the bytes of each number have to be reversed. 
In this case the values convert to - Noise: 18467 x: 586 y: 379
```

When the Cricut responds to commands it also sends a length byte as the first character. Remember this byte does not count as part of the received data. The received data can be formatted in a number of ways, the most common data type is a 16 bit Int or a 'short' that is made up of two bytes. The following is a response received from the Cricut for the above [Mat Bounds] command:

```
Recv: 08 01 3c 00 32 13 62 12 58
```

The first byte is the same described above, we are looking at a total of 9 bytes and the first one tells us to expect 8. The returned data can be interpreted as `01 3C` = 316, `00 32` = 50, `13 62` = 4962, `12 58` = 4696. The focus here is on the data returned, these values are further analyzed on the [Mat Bounds] page.

For more examples click through to each of the above commands.

## Null bytes

Many commands return values that can be interpreted as null, in some programming languages these are considered to be the last character of the string. This will cause problems when these null bytes are present before the string, causing the characters to not display.

## Units

Units used are one Inch is 404 x 404 (roller x stylus). These units will be referred to as ticks.The X axis is the mat movement, and the Y axis is the cutter movement.

# See Also

* [Cricut Communication Specs](./Cricut-Communication-Specs) for the hardware level interface to the Cricut.

[Mat Bounds]: ./Mat-bounds
[Firmware version]: ./Firmware-version
[Status Request]: ./Status-request
[Cartridge Name]: ./Cartridge-name
[Start Transaction]: ./Start-transaction
[Stop Transaction]: ./Stop-transaction
[Unknown Command]: ./Unknown-command
[Move Command]: ./Move-command
[Size Only Command]: ./Size-Only-Command

## Old command page

The messages passed between the Cricut and the PC on the serial connection is pretty simple. Each message starts with a single byte indicating the number of bytes in the packet, followed by a command # if it's a command, followed by data. These commands seem to form the basic command set:

* Command 0x21 (4 bytes) - Start transaction, no reply
* Command 0x22 (4 bytes) - Stop transaction (causes pen to lift if last move command was a cut), no reply
* Command 0x14 (4 bytes) - Status request, 4 byte reply, last byte indicates if mat is loaded
* Command 0x12 (4 bytes) - [Firmware version](./Firmware-version) request, 6 byte reply, last 4 bytes seem to be firmware version (v1.34 = 0x0001 0x0022), first 2 bytes may be model index
* Command 0x18 (4 bytes) - Cartridge name request, 38 byte reply includes cartridge name as ASCII, may also include cartridge version information; first two-byte word is 0x0001 if cartridge is present, else 0x0000
* Command 0x11 (4 bytes) - Mat bounds request, 8 byte reply, four two-byte words corresponding to x_min, y_min, x_max, and y_max, respectively
* Command 0x81 (4 bytes) - Unsure, 4 byte reply, second byte is 0x28 if no cartridge is inserted, 0x00 if "George and Basic Shapes", and 0x20 otherwise (?)
* Command 0x40 (13 bytes) - Move/cut command, 4 byte reply, first 2 bytes of reply always seem to be 0x00

A single command 0x40 can trigger a move or a cut (move with blade down) and groups of 4 of these commands strung together can trigger a simple curve cut (I'm guessing are 4 points that define a bezier curve at this point). All move/cut commands seem to use absolute positioning, as you can position the cut head anywhere on the mat and it will always return to the same position when issuing the same command (the simple move commands at least). The data of command 0x40 looks like it's encrypted using [XXTEA](https://en.wikipedia.org/wiki/XXTEA) or similar encryption.

See the [Command 0x40 Protocol](./Command-0x40-Protocol) page for additional information on command 0x40 encoding.

## Data examples

Some examples of actual bytes sent and received. All values are in hex.

Cricut Cake - these are the commands I've tested so far. Mat coordinates are returned as big-endian integers, perhaps unsigned. Here I got xmin=316, ymin=50, xmax=4962, ymax=4696:

```
Send: 04 14 00 00 00 00
Recv: 04 00 01 00 01

Send: 04 12 00 00 00 00
Recv: 06 00 14 00 02 00 22

Send: 04 11 00 00 00 00
Recv: 08 01 3c 00 32 13 62 12 58

Send: 04 18 00 00 00 00
Recv: 38 00 01 00 21 43 72 69 63 75 74 28 52 29 20 43 
      61 6b 65 20 42 61 73 69 63 73 00 00 00 00 00 00 
      00 00 00 00 00 00 23 
      !Cricut(R) Cake Basics
```
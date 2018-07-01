# System contents

*CRC algorithm is reversed polynom ([See crc32b], bits might be flipped)(http://www.hackersdelight.org/hdcodetxt/crc.c.txt), always 4 byte result*

* **Offset 0:** CRC32 for the range from 4 - 31 (28 byte range)
  * ...
  * **Offset 13:** Model type: (1 Byte)
  * **Offset 14:** Region: (1 Byte)
      * 0x00: US
      * 0x01: EX
      * 0x02: JP
  * **Offset 15:** Main board ID. Must be all uppercase, digits and dash? (Default: AAGX-01A00009999 ?)
  * ...
* **Offset 176:** CRC32 for the range from 180 - 207 (28 byte range)
  * ...
* **Offset 208:** CRC32 for the range from 212 - 239 (28 byte range)
  * ...
* **Offset 256:** CRC32 for the range from 260 - 319 (60 byte range)
  * **Offset 291:** Coin chute type (these might be labelled wrong in segaboot?!)
      * 0x00: Common
      * 0x01: Individual
  * **Offset 292:** Coin service type (these might be labelled wrong in segaboot?!)
      * 0x00: Common
      * 0x01: Individual
  * ...
  * **Offset 295:** Freeplay
      * 0x00: Use coins
      * 0x01: Freeplay
  * **Offset 296:** Coin(s) per coint count (Chute 1)
  * **Offset 297:** Coin(s) per coint count (Chute 2)
  * **Offset 298:** Amount of coins to get extra coin(s)
  * **Offset 299:** Coin(s) per amount of credit
  * **Offset 300:** [OR2] Coins to start
  * **Offset 301:** [OR2] Coins to select 15 course
  * **Offset 302:** [OR2] Coins to select 2drivers
  * ...
* **Offset 320:** Unused padding until offset 512
* **Offset 512:** Mirror of 0 - 511

# Games

## FIXME
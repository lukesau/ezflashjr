Write timing on the cartridge bus as the EZFlashJr sees it, and one case where the stock firmware stores wrong bytes in the save RAM.

# Word of warning

These are measurements from one cart on three consoles, taken inside the FPGA. They are not probe measurements on the console. Times are good to about 12 ns.

# How it was measured

A modified FPGA firmware samples `/WR`, A0-A15 and D0-D7 at 81.8 MHz and keeps the smallest and largest of each time over 16384 writes to `$A000-$BFFF`. A test rom makes the writes and shows the results. The firmware source, the rom and the raw results are at https://github.com/lukesau/ezgb/tree/main/stage0/test-roms/write-timing

# Write timing

Smallest to largest, in ns, single speed / double speed.

| | AGS (GBA SP) | CPU CGB B | CPU CGB |
| --- | --- | --- | --- |
| Address stable before `/WR` falls | 330-378 / 159-195 | 330-354 / 146-171 | 0-354 / 0-171 |
| `/WR` low | 342-378 / 159-195 | 354-366 / 171-183 | 354-366 / 171-183 |
| Address stable after `/WR` rises | 220-256 / 110-134 | 122-256 / 61-134 | 0-256 / 0-134 |
| Data valid after `/WR` falls | 0-24 | 0-12 | 0-24 |
| Data held after `/WR` rises | 24-37 | 24-37 | 24-37 |
| Writes with an address change while `/WR` is low | 0 | 0 | 255+ of 16384 |

`CPU CGB` is the first Game Boy Color CPU, the one with no letter after the name.

# CPU CGB: address lines change after /WR falls

On the `CPU CGB` console, A12 and A14 change during the first 25 ns after `/WR` falls. No other address line does, and it never happens on the other two consoles.

- It goes with the data bus switching. Writes that change the byte show it in at least 255 of 16384 writes. Writes of the value that is already there show it in about 25 to 60.
- Lowering the drive strength of the FPGA's data pins from the stock setting to 2 mA changes nothing.
- The `/WR` pulse and the data timing are the same as on the `CPU CGB B`.

# Effect on the stock firmware

The save RAM is a pSRAM. The FPGA gives it a write strobe for as long as `/WR` is low and the address is in `$A000-$BFFF` with the RAM enabled. There is no delay and no latch: A14 is part of that decode, and A12 goes to the chip.

So on a `CPU CGB`, when A14 reads wrong at the start of a write, the strobe gets a short first pulse at an address that may be wrong in A12. Seen on FW6 and FW7 (FW4 and FW5 make the strobe the same way):

- About 1 in 150000 save RAM writes stores a wrong byte.
- The wrong byte is the new value with some of the 1 bits of the old value left.
- Writing the value that is already there never fails.
- Roms that keep their stack or variables in save RAM crash within minutes. Seen with the color patches of Wario Land and Super Mario Land 2.

# Fix

Starting the pSRAM write strobe 37 to 49 ns after `/WR` falls (3 to 4 cycles of the 81.8 MHz clock) gives no wrong byte in 572 passes of the test on the `CPU CGB`, and both roms run. The strobe still ends with `/WR`.

Things that did not help: ending the strobe early, holding the data to the chip after `/WR` rises, holding A0 to the chip during the write. Counting the delay from the chip select instead of from `/WR` made it about a thousand times worse, because the A14 change restarts the count.

# Open

A 1MB MBC1 rom still fails on the `CPU CGB` with this fix: with `$4000`=1 and `$2000`=3, bank `$21` is mapped instead of `$23`. The same rom with an MBC5 header runs. Cause unknown.

# ![](media/20250802_014610.jpg)DRAMCarrier

Convert an 8-4164 DRAM based CoCo 1 to utilize 2 4464 DRAMs or an SRAM replacement system.

There's minimal logic on the PCB.  The 4164 DRAMs have separate inout and output pins, while the 4464 have a single pin for both. According to the CoCo 1 schematic, bridging these pins together on this PCB might causes issues in bypassing the memory read buffer on the mainboard, so I added a buffer on this adapter to allow the inputs to outputs only doing writes. Otherwise, the design is simpistic, mapping the 8 individual IO signals from each DRAM socket to one of the 2 4464 DRAM footprints.  Care has been taken to preserve the relative order, so D0 on the 4164 and D0 on the 4464 should be the same.

I designed this board to match the 4464 spacing on later CoCo2 models, so that SRAM replacements for that design would also work here.

I am considering creating a run of these designs.  Let me know if there is interest.

## License

Copyright (C) 2025 RETRO Innovations

These files are free designs; you can redistribute them and/or modify
them under the terms of the Creative Commons Attribution-ShareAlike 
4.0 International License.

You should have received a copy of the license along with this
work. If not, see <http://creativecommons.org/licenses/by-sa/4.0/>.

These files are distributed in the hope that they will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
license for more details.

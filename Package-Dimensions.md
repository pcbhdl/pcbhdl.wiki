# Package Dimensions

This page consolidates the dimensions for a number of common component packages. It includes links to the relevant standards and PDF page(s) where the dimensions are defined.

Note that these are component _packages_ only. The dimensions do not reflect pad/landing sizes on PCBs, which are specified by IPC-7251 (through-hole) and IPC-7351 (surface mount).

## SMT (Resistors and Ceramic Capacitors)


## Tantalum Capacitors

## QFP
* Standard: [EDR-7331](http://home.jeita.or.jp/tsc/std-pdf/EDR-7311A.pdf)
* Pitch: (Page 3).
  * 0.3mm, 0.4mm, 0.5mm, 0.65mm, 0.8mm, 1.0mm
* Valid Width x Length (minus terminals): (Page 8).
  * Square 5x5mm, 7x7mm, 10x10mm, 12x12mm, 14x14mm, 16x16mm, 18x18mm, 20x20mm, 24x24mm, 28x28mm, 32x32mm, 36x36mm, 40x40mm.
  * Rectangle: 14x20mm, 28x40mm
  * Multiply Terminal Length * 2 and add to above value to get full package dimensions. 
* Valid Terminal Configurations: 32-376. Consult tables on Page 13.
* Terminal Length: 1.0mm, 1.3mm, 1.6mm. Depends on package height. Consult tables on Page 15.
* LQFP/TQFP/VQFP/WQFP are also specified by this spec. They depend on the package height.
* _Symbol Lp provides the length of the soldered portion of a lead._
* A package can be uniquely identified by seated-height, standoff-height, terminal pitch, and number of terminals (Page 16).

## DIP

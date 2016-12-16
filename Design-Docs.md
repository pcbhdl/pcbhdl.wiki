# Design Entry

* A component gives out nets when requested; initially nets aren't assigned to pins/pads at all.
* Nets can be requested from the component specifically by pin name, or they can be requested by constraint.
* Constraint can be e.g.: "3.3V-capable pin", "clock-capable pin", "pin from bank IOA", "clock-capable pin from bank IOA", any combination thereof.
* Groups of nets can also be requested, e.g. "I2C". These groups of nets carry implicit constraints such as "SCL and SDA should be assigned to the same physical interface".
* After all nets are assigned, a prepare step runs that takes all constraints and converts them to ASP rules, then passes to [clasp](https://potassco.org/clasp/).
* Things like automatically selecting the bank voltage based on the IO standard might be possible.

* Strongly typed buses, interfaces

# Hierarchial design / Parameterizable Modules

# DRC

* DRC is structured like a lattice internally. Initially, every net is in the top state; direct connections of nets as well as connections through actives, passives move the state through the lattice of states. Lattices can be deep, e.g. an LVCMOS33 input that is also LVCMOS17 capable could be moved down multiple times depending on what it's connected to.
* Propagation of uncertainty.
* Not connecting two inputs or two outputs together.
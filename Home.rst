
NBT’s documentation
*******************

NBT is a Named Binary Tag parser based upon the specification by
Markus Persson.

From the `Named Binary Tag specification
<wiki/Specification#nbt-specification>`_:

..

   “NBT (Named Binary Tag) is a tag based binary format designed to
   carry large amounts of binary data with smaller amounts of
   additional data.”

This project also contains helper classes for dealing with Regions,
Chunks and World folders in Minecraft, the main use case for the NBT
format.


``nbt`` Package
===============


Modules
-------

* `nbt.nbt Module <wiki/Nbt>`_
* `nbt.chunk Module <wiki/Chunk>`_
* `nbt.region Module <wiki/Region>`_
* `nbt.world Module <wiki/World>`_

Constants
---------

``nbt.VERSION = (1, 5, 0)``

   NBT version as tuple. Note that the major and minor revision number
   are  always present, but the patch identifier (the 3rd number) is
   only used in 1.4.


Functions
---------

**nbt._get_version()**

   Return the NBT version as string.


Auxiliary Documentation
=======================

* `Examples <wiki/Examples>`_
* `Named Binary Tag specification <wiki/Specification>`_
* `Changelog <wiki/Changelog>`_
* `Unit tests <wiki/Tests>`_
* `Documentation (information for maintainers of the NBT package)
  <wiki/Documentation>`_

Indices and tables
==================

* `Index <wiki/Genindex>`_

* `Module Index <wiki/Py-Modindex>`_

* `Search Page <wiki/Search>`_

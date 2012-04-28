.. _module-nbt-region:


``nbt.region`` Module
*********************

Handle a region file, containing 32x32 chunks For more info of the
region file format look:
`http://www.minecraftwiki.net/wiki/Beta_Level_Format
<http://www.minecraftwiki.net/wiki/Beta_Level_Format>`_

exception exception nbt.region.RegionHeaderError(msg)

   Bases: ```exceptions.Exception`` <http://docs.python.org/3.2/librar
   y/exceptions.html#exceptions.Exception>`_

   Error in the header of the region file for a given chunk.

   __init__(msg)

exception exception nbt.region.ChunkHeaderError(msg)

   Bases: ```exceptions.Exception`` <http://docs.python.org/3.2/librar
   y/exceptions.html#exceptions.Exception>`_

   Error in the header of a chunk.

   __init__(msg)

exception exception nbt.region.ChunkDataError(msg)

   Bases: ```exceptions.Exception`` <http://docs.python.org/3.2/librar
   y/exceptions.html#exceptions.Exception>`_

   Error in the data of a chunk, included the bytes of length and byte
   version.

   __init__(msg)

class class nbt.region.RegionFile(filename=None, fileobj=None)

   Bases: ``object``

   A convenience class for extracting NBT files from the Minecraft
   Beta Region Format.

   __init__(filename=None, fileobj=None)

   init_header()

   parse_header()

      Read the region header and stores: offset, length and status.

   parse_chunk_headers()

   locate_free_space()

   get_chunks()

      Return coordinates and length of all chunks.

      Warning: despite the name, this function does not actually
      return the chunk, but merely it's metadata. Use get_chunk(x,z)
      to get the NBTFile, and then Chunk() to get the actual chunk.

   get_chunk_coords()

      Return coordinates and length of all chunks.

   iter_chunks()

      Return an iterater over all chunks present in the region.
      Warning: this function returns a NBTFile() object, use
      Chunk(nbtfile) to get a Chunk instance.

   get_timestamp(x, z)

      Return the timestamp of when this region file was last modified.

   chunk_count()

   get_nbt(x, z)

   get_chunk(x, z)

      Return a NBTFile

   write_chunk(x, z, nbt_file)

      A smart chunk writer that uses extents to trade off between
      fragmentation and cpu time.

   unlink_chunk(x, z)

      Remove a chunk from the header of the region file (write zeros
      in the offset of the chunk). Using only this method leaves the
      chunk data intact, fragmenting the region file (unconfirmed).
      This is an start to a better function remove_chunk

.. _module-nbt-region:


``nbt.region`` Module
*********************

Handle a region file, containing 32x32 chunks For more info of the region file
format look: http://www.minecraftwiki.net/wiki/Beta_Level_Format

**exception nbt.region.NoRegionHeader(msg)**

    Bases: `exceptions.Exception
    <http://docs.python.org/3.2/library/exceptions.html#exceptions.Exception>`_

    The size of the region file is too small to contain a header.

    **__init__(msg)**

**exception nbt.region.RegionHeaderError(msg)**

    Bases: `exceptions.Exception
    <http://docs.python.org/3.2/library/exceptions.html#exceptions.Exception>`_

    Error in the header of the region file for a given chunk.

    **__init__(msg)**

**exception nbt.region.ChunkHeaderError(msg)**

    Bases: `exceptions.Exception
    <http://docs.python.org/3.2/library/exceptions.html#exceptions.Exception>`_

    Error in the header of a chunk, included the bytes of length and byte
    version.

    **__init__(msg)**

**exception nbt.region.ChunkDataError(msg)**

    Bases: `exceptions.Exception
    <http://docs.python.org/3.2/library/exceptions.html#exceptions.Exception>`_

    Error in the data of a chunk.

    **__init__(msg)**

**class nbt.region.RegionFile(filename=None, fileobj=None)**

    Bases: ``object``

    A convenience class for extracting NBT files from the Minecraft Beta
    Region Format.

    **__init__(filename=None, fileobj=None)**

        Read a region file by filename of file object.  If a fileobj is
        specified, it is not closed after use; it is the callers responibility
        to close that.

    ``header = None``

        dict containing the metadata found in the 8 kiByte header: (x,y):
        (offset, sectionlength, timestamp, status) offset counts in 4 kiByte
        sectors, starting from the start of the file. (24 bit int) blocklength
        is in 4 kiByte sectors (8 bit int) timestamp is a Unix timestamps
        (seconds since epoch) (32 bits) status is determined from offset,
        sectionlength and file size. Status can be any of: -
        STATUS_CHUNK_IN_HEADER - STATUS_CHUNK_OUT_OF_FILE - STATUS_CHUNK_OK -
        STATUS_CHUNK_NOT_CREATED

    ``chunk_headers = None``

        dict containing the metadata found in each chunk block: (x,y):
        (length, compression, chunk_status) chunk length in bytes, starting
        from the compression byte (32 bit int) compression is 1 (Gzip) or 2
        (bzip) (8 bit int) chunk_status is determined from sectionlength and
        status (as found in the header). chunk_status can be any of: -
        STATUS_CHUNK_MISMATCHED_LENGTHS (status will be STATUS_CHUNK_OK) -
        STATUS_CHUNK_ZERO_LENGTH (status will be STATUS_CHUNK_OK) -
        STATUS_CHUNK_IN_HEADER - STATUS_CHUNK_OUT_OF_FILE - STATUS_CHUNK_OK -
        STATUS_CHUNK_NOT_CREATED If the chunk is not defined, the tuple is
        (None, None, STATUS_CHUNK_NOT_CREATED)

    **get_size()**

        Returns the file object size.

    **init_header()**

    **parse_header()**

        Read the region header and stores: offset, length and status.

    **parse_chunk_headers()**

    **locate_free_space()**

    **get_chunks()**

        Return coordinates and length of all chunks.

        Warning: despite the name, this function does not actually return the
        chunk, but merely it's metadata. Use get_chunk(x,z) to get the
        NBTFile, and then Chunk() to get the actual chunk.

    **get_chunk_coords()**

        Return coordinates and length of all chunks.

    **iter_chunks()**

        Return an iterater over all chunks present in the region. Warning:
        this function returns a NBTFile() object, use Chunk(nbtfile) to get a
        Chunk instance.

    **get_timestamp(x, z)**

        Return the timestamp of when this region file was last modified.

    **chunk_count()**

    **get_nbt(x, z)**

    **get_chunk(x, z)**

        Return a NBTFile

    **write_chunk(x, z, nbt_file)**

        A simple chunk writer.

    **unlink_chunk(x, z)**

        Remove a chunk from the header of the region file (write zeros in the
        offset of the chunk). Fragmentation is not a problem, Minecraft and
        this nbt library write chunks in old free spaces when possible.

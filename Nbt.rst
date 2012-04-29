.. _module-nbt-nbt:


``nbt.nbt`` Module
******************

Handle the NBT (Named Binary Tag) data format

**``exception nbt.nbt.MalformedFileError``**

    Bases: `exceptions.Exception
    <http://docs.python.org/3.2/library/exceptions.html#exceptions.Exception>`_

    Exception raised on parse error.

**``class nbt.nbt.TAG(value=None, name=None)``**

    Bases: ``object``

    TAG, a variable with an intrinsic name.

    **``id = None``**

    **``__init__(value=None, name=None)``**

    **``tag_info()``**

        Return Unicode string with class, name and unnested value.

    **``valuestr()``**

        Return Unicode string of unnested value. For iterators, this returns a
        summary.

    **``pretty_tree(indent=0)``**

        Return formated Unicode string of self, where iterable items are
        recursively listed in detail.

    **``__unicode__()``**

        Return a unicode string with the result in human readable format.
        Unlike valuestr(), the result is recursive for iterators till at least
        one level deep.

    **``__str__()``**

        Return a string (ascii formated for Python 2, unicode for Python 3)
        with the result in human readable format. Unlike valuestr(), the
        result is recursive for iterators till at least one level deep.

    **``__repr__()``**

        Return a string (ascii formated for Python 2, unicode for Python 3)
        describing the class, name and id for debugging purposes.

**``class nbt.nbt.TAG_Byte(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 byte.

    **``id = 1``**

    **``fmt = <Struct object at 0x110771228>``**

**``class nbt.nbt.TAG_Short(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 short.

    **``id = 2``**

    **``fmt = <Struct object at 0x110771260>``**

**``class nbt.nbt.TAG_Int(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 int.

    **``id = 3``**

    **``fmt = <Struct object at 0x110771298>``**

        Struct(">i"), 32-bits integer, big-endian

**``class nbt.nbt.TAG_Long(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 long.

    **``id = 4``**

    **``fmt = <Struct object at 0x11073f378>``**

**``class nbt.nbt.TAG_Float(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 IEEE-754 floating point number.

    **``id = 5``**

    **``fmt = <Struct object at 0x1107712d0>``**

**``class nbt.nbt.TAG_Double(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt._TAG_Numeric``

    Represent a single tag storing 1 IEEE-754 double precision floating point
    number.

    **``id = 6``**

    **``fmt = <Struct object at 0x110771308>``**

**``class nbt.nbt.TAG_Byte_Array(name=None, buffer=None)``**

    Bases: ``nbt.nbt.TAG``, `_abcoll.MutableSequence
    <http://docs.python.org/3.2/library/collections.html#_abcoll.MutableSequence>`_

    TAG_Byte_Array, comparable to a collections.UserList with an intrinsic
    name whose values must be bytes

    **``id = 7``**

    **``__init__(name=None, buffer=None)``**

    **``__len__()``**

    **``__iter__()``**

    **``__contains__(item)``**

    **``__getitem__(key)``**

    **``__setitem__(key, value)``**

    **``__delitem__(key)``**

    **``insert(key, value)``**

    **``valuestr()``**

    **``__unicode__()``**

    **``__str__()``**

**``class nbt.nbt.TAG_Int_Array(name=None, buffer=None)``**

    Bases: ``nbt.nbt.TAG``, `_abcoll.MutableSequence
    <http://docs.python.org/3.2/library/collections.html#_abcoll.MutableSequence>`_

    TAG_Int_Array, comparable to a collections.UserList with an intrinsic name
    whose values must be integers

    **``id = 11``**

    **``__init__(name=None, buffer=None)``**

    **``update_fmt(length)``**

        Adjust struct format description to length given

    **``__len__()``**

    **``__iter__()``**

    **``__contains__(item)``**

    **``__getitem__(key)``**

    **``__setitem__(key, value)``**

    **``__delitem__(key, value)``**

    **``insert(key, value)``**

    **``valuestr()``**

**``class nbt.nbt.TAG_String(value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt.TAG``, `_abcoll.Sequence
    <http://docs.python.org/3.2/library/collections.html#_abcoll.Sequence>`_

    TAG_String, comparable to a collections.UserString with an intrinsic name

    **``id = 8``**

    **``__init__(value=None, name=None, buffer=None)``**

    **``__len__()``**

    **``__iter__()``**

    **``__contains__(item)``**

    **``__getitem__(key)``**

    **``__repr__()``**

**``class nbt.nbt.TAG_List(type=None, value=None, name=None, buffer=None)``**

    Bases: ``nbt.nbt.TAG``, `_abcoll.MutableSequence
    <http://docs.python.org/3.2/library/collections.html#_abcoll.MutableSequence>`_

    TAG_List, comparable to a collections.UserList with an intrinsic name

    **``id = 9``**

    **``__init__(type=None, value=None, name=None, buffer=None)``**

    **``__len__()``**

    **``__iter__()``**

    **``__contains__(item)``**

    **``__getitem__(key)``**

    **``__setitem__(key, value)``**

    **``__delitem__(key, value)``**

    **``insert(key, value)``**

    **``__repr__()``**

    **``valuestr()``**

    **``__unicode__()``**

    **``__str__()``**

    **``pretty_tree(indent=0)``**

**``class nbt.nbt.TAG_Compound(buffer=None)``**

    Bases: ``nbt.nbt.TAG``, `_abcoll.MutableMapping
    <http://docs.python.org/3.2/library/collections.html#_abcoll.MutableMapping>`_

    TAG_Compound, comparable to a collections.OrderedDict with an intrinsic
    name

    **``id = 10``**

    **``__init__(buffer=None)``**

    **``__len__()``**

    **``__iter__()``**

    **``__contains__(key)``**

    **``__getitem__(key)``**

    **``__setitem__(key, value)``**

    **``__delitem__(key)``**

    **``keys()``**

    **``iteritems()``**

    **``__unicode__()``**

    **``__str__()``**

    **``valuestr()``**

    **``pretty_tree(indent=0)``**

**``class nbt.nbt.NBTFile(filename=None, buffer=None, fileobj=None)``**

    Bases: ``nbt.nbt.TAG_Compound``

    Represent an NBT file object.

    **``__init__(filename=None, buffer=None, fileobj=None)``**

    **``parse_file(filename=None, buffer=None, fileobj=None)``**

        Completely parse a file, extracting all tags.

    **``write_file(filename=None, buffer=None, fileobj=None)``**

        Write this NBT file to a file.

    **``__repr__()``**

        Return a string (ascii formated for Python 2, unicode for Python 3)
        describing the class, name and id for debugging purposes.

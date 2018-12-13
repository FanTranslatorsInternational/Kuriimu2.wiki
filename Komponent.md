## Komponent

1. <a href="#description">Description</a>
1. <a href="#binaryreaderx">BinaryReaderX</a>
1. <a href="#binarywriterx">BinaryWriterX</a>
1. <a href="#attributes">Attributes</a>

<a name="description" />

## Description

Komponent is an independant base library used by most plugins developed by the Kuriimu 2 dev team. Its main features are <a href="#binaryreaderx">BinaryReaderX</a> and <a href="#binarywriterx">BinaryWriterX</a>, which are extensions of System.IO.BinaryReader and System.IO.BinaryWriter.

<a name="binaryreaderx" />

## BinaryReaderX

1. <a href="#brx-description">Description</a>
1. <a href="#brx-constructors">Constructors</a>
1. <a href="#read-peek-strings">String reading and peeking</a>
1. <a href="#seek-alignment">Alignment</a>
1. <a href="#read-bits">Bit Reading</a>
1. <a href="#read-generic">Reading generic types</a>

<a name="brx-description" />

### Description

BinaryReaderX is an extension of System.IO.BinaryReader with the following changes made.

<a name="brx-constructors" />

### Constructors

BinaryReaderX allows for optional parameters to decide endianess, bit order, and buffer size for bit reading (explained in <a href="#read-bits">Bit Reading</a>).

Endianess, BitOrder and BlockSize are changeable after the objects creation.

Example for different endianess reading based on the following content of a stream <tt>ms</tt>

<tt>00 00 00 01</tt>

```cs
using (var brx = new BinaryReaderX(ms, ByteOrder.LittleEndian)) {
    var leInt = brx.ReadInt32();    //leInt now contains the value 0x01000000
}
```

```cs
using (var brx = new BinaryReaderX(ms, ByteOrder.BigEndian)) {
    var beInt = brx.ReadInt32();    //beInt now contains the value 0x00000001
}
```

<a name="read-peek-strings" />

### String reading and peeking

The ReadString method allows for reading a string with a specified length and/or encoding. It does advance the stream position.

The PeekString method allows for peeking a string with a specified offset, length and/or encoding. It doesn't advance the stream position.

Example for different ReadString and PeekString scenarios based on the following content of a stream <tt>ms</tt>

<tt>54 68 69 73 20 69 73 20 61 20 73 74 72 69 6e 67</tt> "This is a string" in ASCII

```cs
using (var brx = new BinaryReaderX(ms)) {
    var str = brx.ReadString(16);    //str now contains "This is a string"

    brx.BaseStream.Position = 0;
    str = brx.ReadString(6);         //str now contains "This i"

    brx.BaseStream.Position = 0;
    str = brx.ReadString(16, Encoding.UTF8);    //str now contains "This is a string"

    brx.BaseStream.Position = 0;
    str = brx.ReadString(6, Encoding.Unicode);    //str now contains "桔獩椠", which doesn't make sense, because of the encoding given
}
```

```cs
using (var brx = new BinaryReaderX(ms)) {
    //this shortcut method is meant to be used for peeking a magic num,
    //at the beginning of a file, which mostly is just 4 bytes long
    var str = brx.PeekString();     //str now contains "This"; The default value of length is 4

    str = brx.PeekString(16);       //str now contains "This is a string" and didn't advance the position

    str = brx.PeekString(4, 6);     //str now contains " is a "

    //the offset value is always applied to the beginning of a stream
    brx.BaseStream.Position = 6;
    str = brx.PeekString(4, 6);         //str now contains " is a "

    brx.BaseStream.Position = 0;
    str = brx.PeekString(0, 16, Encoding.UTF8);    //str now contains "This is a string"

    str = brx.PeekString(0, 6, Encoding.Unicode);    //str now contains "桔獩椠", which doesn't make sense, because of the encoding given
}
```

There are also already some shortcut methods given, to read null-terminated strings. All strings are either read up to 999 chars or until the null terminator was reached. An exception will be thrown if the end of stream was reached.

Given is the following stream content
<tt>54 68 69 73 20 69 73 20 61 20 73 74 72 69 6e 67 00 00</tt> "This is a string\0\0" in ASCII

```cs
using (var brx = new BinaryReaderX(ms)) {
    var str = brx.ReadCStringASCII();    //str now contains "This is a string"

    brx.BaseStream.Position = 0;
    str = brx.ReadCStringUTF16();        //str now contains "桔獩椠⁳⁡瑳楲杮"

    brx.BaseStream.Position = 0;
    str = brx.ReadCStringSJIS();        //str now contains "This is a string"
}
```

<a name="seek-alignment" />

### Alignment

Most file formats work with different alignments, to for example create either blocks of data for encryption or compression or to align data for better performance on certain processor architectures. To make seeking to those aligned positions easier, there is a method SeekAlignment.

Example for seeking alignment based on the following content of a stream <tt>ms</tt>

```
FF FF 00 01 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
FF FF 00 02 00 00 00 00 00 00 00 00 00 00 00 00
```

```cs
using (var brx = new BinaryReaderX(ms)) {
    var value = brx.ReadInt32();    //value now contains 0x0100FFFF

    brx.SeekAlignment(0x20);        //current position 4 will be aligned to the next multiple of 0x20
    //position now is 0x20
    value = brx.ReadInt32();        //value now contains 0x0200FFFF
}
```

<a name="read-bits" />

### Bit Reading

Some file formats contain bitfields, to hold more data in a smaller range of bytes. To coordinate bit reading the <a href="#brx-contructors">constructors</a> allow the optional parameters bitOrder and blockSize.

To achieve bit reading, a buffer is filled with a certain amount of bytes when reading bits. BlockSize defines how big this buffer is and can only be 1, 2, 4, or 8 bytes, since most file formats are designed to have bitfields with a size of a power of 2.

Like Endianess, there are also 2 different ways to read bits. From most-significant bit or least-significant bit.
There are 4 possible ways to define bitOrder:
* MSBFirst (most-significant bit first)
* LSBFirst (least-significant bit first)
* HighestAddressFirst (in combination with LittleEndian equivalent to MSBFirst, in combination with BigEndian equivalent to LSBFirst)
* LowestAddressFirst (in combination with LittleEndian equivalent to LSBFirst, in combination with BigEndian equivalent to MSBFirst)

The 2 address modes for bitOrder are meant to set bitOrder dynamically, based on endianess. One can set bitOrder definitly with either MSBFirst or LSBFirst, regardless of endianess.

Example for reading bits based on the following content of a stream <tt>ms</tt>

```
FF FF 00 01 00 00 00 11 00 00 00 01 22 22 22 22
FF 01 02 03 00 00 00 00 00 00 00 00 00 00 00 00
```

```cs
using (var brx = new BinaryReaderX(ms, ByteOrder.LittleEndian, BitOrder.MSBFirst, 8)) {
    var value = brx.ReadBits(3);    //value now contains 0 (due to the 8 buffer bytes being read as little endian and most-significant bit first)
    //the stream position is advanced to 8, due to blockSize being 8
    //bits are read from the buffer until it's empty
    //the private bitBuffer currently contains data 0x110000000100FFFF

    //Due to ReadBits returning a long, the result also can only contain up to 64 bits
    //Reading >64 bits will shift the first read bits out of the result
    var value2 = brx.ReadBits(65);    //value2 now contains 0x10000000100FFFF2
    //First the remaining 61 bits of the buffer are read; then the buffer is filled up again with 8 bytes read in little endian; and another 4 bits are read
    //the very first bit read in this call, was shifted out of the result
    // stream position is now 16

    //Reading a normal value will reset the bit buffer
    var value3 = brx.ReadInt32();    //value3 now contains 0x030201FF
}
```

<a name="read-generic" />

### Reading generic types

Since file formats contain data in different structures, one can use the method ReadStruct<> to read data directly into a class or struct, defining that structure through data types.

ReadStruct<> supports every primitive (signed/unsigned), strings, floating point types (float, double, decimal), enums, strings, arrays, List<>, and classes/structs. Every other type will throw an UnsupportedTypeException.

ReadMultiple<> takes in a count and executes ReadStruct<> multiple times. It returns an IEnumerable of the read generic type.

Lengths for strings, arrays and List<> need to be decorated with a FixedLengthAttribute or VariableLengthAttribute, else their value will be set to null.

Example for reading a class based on the following content of a stream <tt>ms</tt>

```
00 11 11 22 22 22 22 33 33 33 33 33 33 33 33 00
```

```cs
public class ExampleClass {
    public byte val1;
    public short val2;
    public int val3;
    public long val4;
    public bool val5;
}

using (var brx = new BinaryReaderX(ms)) {
    var example = brx.ReadStruct<ExampleClass>();
    //example.val3 would now contain 0x22222222
}
```

<a name="binarywriterx" />

## BinaryWriterX

1. <a href="#bwx-description">Description</a>
1. <a href="#bwx-constructors">Constructors</a>
1. <a href="#write-strings">String writing</a>
1. <a href="#write-alignment-padding">Alignment/Padding</a>
1. <a href="#write-bits">Bit Writing</a>
1. <a href="#write-generic">Writing generic types</a>

<a name="bwx-description" />

### Description

BinaryWriterX is an extension of System.IO.BinaryWriter with the following changes made.

<a name="bwx-constructors" />

### Constructors

BinaryWriterX allows for optional parameters to decide endianess, bit order, and buffer size for bit writing (explained in <a href="#write-bits">Bit Writing</a>).

Endianess, BitOrder and BlockSize are changeable after the objects creation.

Example for different endianess writing in a stream <tt>ms</tt>

```cs
using (var bwx = new BinaryWriterX(ms, ByteOrder.LittleEndian)) {
    bwx.Write(0x00000001);    //now the content of the stream is "01 00 00 00"
}
```

```cs
using (var bwx = new BinaryWriterX(ms, ByteOrder.BigEndian)) {
    bwx.Write(0x00000001);    //now the content of the stream is "00 00 00 01"
}
```

<a name="write-strings" />

### String writing

There are two possibilities for writing strings with BinaryWriterX.

First being the normal override of ``Write(string value)``. This method encodes the input as ASCII, writes a leading count of total bytes used by the encoded string before it, and adds a null-terminator. The count of total bytes can at max be 255, else you need to expect overflows to a wrong count.

Second being the method WriteString. It takes in a string value, encoding, optionally a boolean to disable the leading count, and optionally a boolean to disable adding a null-terminator. Writing a leading count and adding a null-terminator are true by default.

Example for different string writing scenarios in a stream <tt>ms</tt>

```cs
using (var bwx = new BinaryWriterX(ms)) {
    bwx.Write("This is a string");
    //now the content of the stream is "11 54 68 69 73 20 69 73 20 61 20 73 74 72 69 6e 67 00"

    bwx.BaseStream.Position = 0;     //for convenience, assume the stream to be empty again
    bwx.WriteString("This is a string", Encoding.ASCII, false, false);
    //now the content of the stream is "54 68 69 73 20 69 73 20 61 20 73 74 72 69 6e 67"

    bwx.BaseStream.Position = 0;     //for convenience, assume the stream to be empty again
    bwx.WriteString("Hör doch auf", Encoding.UTF8, true, false);    //tl;dr "Hör doch auf" means "Just stop it"
    //now the content of the stream is "0d 48 c3 b6 72 20 64 6f 63 68 20 61 75 66"
}
```

<a name="write-alignment-padding" />

### Alignment/Padding

Most file formats work with different alignments, to for example create either blocks of data for encryption or compression or to align data for better performance on certain processor architectures. Unused memory between the last byte of relevant data and the aligned position often is filled with the same byte (in most cases being 0).

WriteAlignment writes the same byte until a multiple of a certain value is reached.<br>
WritePadding writes the same byte for certain times and is therefore equal to ``Write(byte[] value)``.<br>
In both cases the default byte to write is 0.

Example for writing alignment and padding in a stream <tt>ms</tt>

```cs
using (var bwx = new BinaryWriterX(ms)) {
    bwx.WritePadding(13);
    //now the content of the stream is "00 00 00 00 00 00 00 00 00 00 00 00 00"

    bwx.BaseStream.Position = 0;
    bwx.WritePadding(13, 0xFF);
    //now the content of the stream is "FF FF FF FF FF FF FF FF FF FF FF FF FF"
    
    bwx.BaseStream.Position = 0;
    bwx.WriteAlignment(0x20, 0x11);    //this writes 0x11 until the stream position reaches a multiple of 0x20
    //now the content of the stream is
    //11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11
    //11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11
}
```

### Needs editing from here on out

<a name="read-bits" />

### Bit Reading

Some file formats contain bitfields, to hold more data in a smaller range of bytes. To coordinate bit reading the <a href="#brx-contructors">constructors</a> allow the optional parameters bitOrder and blockSize.

To achieve bit reading, a buffer is filled with a certain amount of bytes when reading bits. BlockSize defines how big this buffer is and can only be 1, 2, 4, or 8 bytes, since most file formats are designed to have bitfields with a size of a power of 2.

Like Endianess, there are also 2 different ways to read bits. From most-significant bit or least-significant bit.
There are 4 possible ways to define bitOrder:
* MSBFirst (most-significant bit first)
* LSBFirst (least-significant bit first)
* HighestAddressFirst (in combination with LittleEndian equivalent to MSBFirst, in combination with BigEndian equivalent to LSBFirst)
* LowestAddressFirst (in combination with LittleEndian equivalent to LSBFirst, in combination with BigEndian equivalent to MSBFirst)

The 2 address modes for bitOrder are meant to set bitOrder dynamically, based on endianess. One can set bitOrder definitly with either MSBFirst or LSBFirst, regardless of endianess.

Example for reading bits based on the following content of a stream <tt>ms</tt>

```
FF FF 00 01 00 00 00 11 00 00 00 01 22 22 22 22
FF 01 02 03 00 00 00 00 00 00 00 00 00 00 00 00
```

```cs
using (var brx = new BinaryReaderX(ms, ByteOrder.LittleEndian, BitOrder.MSBFirst, 8)) {
    var value = brx.ReadBits(3);    //value now contains 0 (due to the 8 buffer bytes being read as little endian and most-significant bit first)
    //the stream position is advanced to 8, due to blockSize being 8
    //bits are read from the buffer until it's empty
    //the private bitBuffer currently contains data 0x110000000100FFFF

    //Due to ReadBits returning a long, the result also can only contain up to 64 bits
    //Reading >64 bits will shift the first read bits out of the result
    var value2 = brx.ReadBits(65);    //value2 now contains 0x10000000100FFFF2
    //First the remaining 61 bits of the buffer are read; then the buffer is filled up again with 8 bytes read in little endian; and another 4 bits are read
    //the very first bit read in this call, was shifted out of the result
    // stream position is now 16

    //Reading a normal value will reset the bit buffer
    var value3 = brx.ReadInt32();    //value3 now contains 0x030201FF
}
```

<a name="read-generic" />

### Reading generic types

Since file formats contain data in different structures, one can use the method ReadStruct<> to read data directly into a class or struct, defining that structure through data types.

ReadStruct<> supports every primitive (signed/unsigned), strings, floating point types (float, double, decimal), enums, strings, arrays, List<>, and classes/structs. Every other type will throw an UnsupportedTypeException.

ReadMultiple<> takes in a count and executes ReadStruct<> multiple times. It returns an IEnumerable of the read generic type.

Lengths for strings, arrays and List<> need to be decorated with a FixedLengthAttribute or VariableLengthAttribute, else their value will be set to null.

Example for reading a class based on the following content of a stream <tt>ms</tt>

```
00 11 11 22 22 22 22 33 33 33 33 33 33 33 33 00
```

```cs
public class ExampleClass {
    public byte val1;
    public short val2;
    public int val3;
    public long val4;
    public bool val5;
}

using (var brx = new BinaryReaderX(ms)) {
    var example = brx.ReadStruct<ExampleClass>();
    //example.val3 would now contain 0x22222222
}
```
Enum FileMode
{
	READ,
	WRITE,
	READ_WRITE
}

Enum FileDisp
{
	CREATE_PERSISTENT,
	CREATE,
	OPEN_PERSISTENT,
	OPEN,
	TRUNCATE
}

Class BaseFile
{
	Priv Str_8 path
	Priv Str_8 fullName
	Priv Str_8 name
	Priv Str_8 extension
	Priv FileMode mode
	Priv FileDisp disp
	
	~BaseFile()
	{
	}

	BaseFile()
	{
	}

	BaseFile(Const Str_8 *filePath, Const FileMode mode, Const FileDisp disp)
	{
	}

	BaseFile(Mv BaseFile &file)
	{
	}

	BaseFile(Const BaseFile *file)
	{
	}
	
	BaseFile(Const BaseFile file)
	{
	}

	Void =(Mv BaseFile &file)
	{
	}

	Void =(Const BaseFile *file)
	{
	}
	
	Void =(Const BaseFile file)
	{
	}

	Virt Const Byte *() Const = Null

	Virt Byte *() = Null

	Virt Void Release() = Null

	Virt Bool IsMapped() Const = Null

	Virt UInt_64 MapSize() Const = Null

	Virt Void Map(Const UInt_64 offset, Const UInt_64 size) = Null

	Virt Void Unmap() = Null

	Virt Void FlushMap() = Null

	Virt UInt_64 Write(Const Byte *Const data, Const UInt_64 size) = Null

	Void WriteStr(Const Char_8 *Const str, Const UInt_64 size)
	{
	}

	Void WriteStr(Const Str_8 *str)
	{
	}

	Void WriteVector(Const Vector<Byte> *vec)
	{
	}

	Virt UInt_64 Read(Byte* Const buffer, Const UInt_64 size) = Null

	Void ReadStr(Char_8 *Const buffer, UInt_64 *size)
	{
	}

	Str_8 ReadStr(Const UInt_64 size)
	{
	}

	Vector<Byte> ReadVector(Const UInt_64 size)
	{
	}

	Virt Void Seek(UInt_64 index) = Null

	Virt Void SeekBeginning() = Null

	Virt Void SeekEnd() = Null

	Virt Void Truncate(Const UInt_64 size) = Null

	Virt UInt_64 Size() Const = Null

	Str_8 GetPath() Const
	{
	}

	Str_8 GetFullName() Const
	{
	}

	Str_8 GetName() Const
	{
	}

	Str_8 GetExtension() Const
	{
	}

	Virt Bool IsValid() Const = Null

	Static Void Rename(Const Str_8 *filePath, Const Str_8 *newName)
	{
	}

	Static Str_8 ParseFullName(Const Str_8 *filePath)
	{
	}

	Static Str_8 ParseName(Const Str_8 *filePath)
	{
	}

	Static Str_8 ParseExt(Const Str_8 *filePath)
	{
	}
}
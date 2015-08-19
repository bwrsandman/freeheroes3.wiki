# Def Format
Animations
```
 <Header> { <GroupHeader> }   <Data>
```

## DEF Header format:
* Offset: 0x0 bytes
* Size: 0x310 bytes
```
  <TypeOfDef (int32)> <Width (int32)> <Height (int32)> <GroupsCount (int32)> <Palette (Byte[0x300])>
```

## DEF Group format

* Offset: 0x310 bytes
* Size: 0x10 + IndexCount * 0x10 bytes

Contains a list of item names (typically .pcx files) followed by a list of their offsets

```
<GroupHeader> {ItemName} {ItemPtr}
```

### DEF GroupHeader format
* Offset: 0x310 [+ 0x10 * iGroup] bytes
* Size: 0x10 bytes
```
<GroupIndex (int32)> <IndexCount (int32)> <Unknown (Byte[0x8])>
```

### Def Group Item Name format

This is typically the filename to a .pcx file

* Offset: 0x10 bytes from Group Header
* Size: 0xC
```
<ItemName (char32[0xC])>
```

### Def Group Item Pointer format

This is an offset from the the beginning of the file to the start of the data section of a group item. The file ends when a new group item begins or when `EOF` is reached.

* Offset: 0x1C bytes from the Group Header
* Size: 0x4

```
<ItemOffset(int32)>
```

## Data Section

Should contain .pcx compressed image data appended together at offsets from the Groups section

* Offset: 0x310 + GroupsCount * 0x10 + TotalIndexCount * 0x10
* Size: Variable. From Offset to `EOF`
```
<Data>
```
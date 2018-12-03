Archive file structure

**Header**
- signature `76 69 6b 74 6f 72`
- number of files (4 bytes)
- [md5 of filename (16 bytes), offset from end of header (4 bytes)]...

**Body**
- [padding (10 bytes), file contents]...
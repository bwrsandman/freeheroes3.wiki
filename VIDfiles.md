# VID Files

These files pack [Bink (bnk)](https://en.wikipedia.org/wiki/Bink_Video) and [Smacker (smk)](https://en.wikipedia.org/wiki/Smacker_video) videos in a sort of tar format.

## Structure
The first 4 bytes declare how many files are packed. There will be that many declarations before the data stream.

The declaration include a 10 char string indicating the name of the vid file and 4 bytes indicating its start index in the packed file.

The actual raw data starts immediately after the declaration and corresponds to the data between the start index of the current and next vid file from the declaration.


```c
struct vid_file {
    unsigned char num_files;      // 0x4 bytes
    struct {
        char filename[0xA];       // 0x28 bytes
        unsigned char fileindex;  // 0x4 bytes
    } header[num_files];          // num_files * 0x2C bytes
    vid_data_buffer vid_data[];   // rest of file
};
```

## Unpacking

The following python code unpacks a vid file:

```python
#!/usr/bin/env python3

endianness = "little"
filename_size = 0x28
some_int_size = 0x4
header_size = filename_size + some_int_size

class VidFile():
    """Structure containing metadata of packed vid file and
    meant to contain file data
    """
    def __init__(self, raw_header_bytes):
        """Parse VidFile metadata:
        * File Name
        * Index of data start

        :param bytes raw_header_bytes: Bytes corresponding 
        to the declaration of the packed file
        """
        assert len(raw_header_bytes) == header_size
        raw_filename = raw_header_bytes[:filename_size]
        raw_fileindex = raw_header_bytes[filename_size:]
        self.filename = raw_filename.split(b"\0", 1)[0].decode()
        self.fileindex = int.from_bytes(raw_fileindex, endianness)
    
    def __repr__(self):
        return "filename: %s, fileindex: 0x%X" % (
            self.filename, self.fileindex
        )

def unpack_vid_file(vid_filepath):
    """Read a .vid file and return an array of interpreted data
    To write the files run: 
    `for header in headers: open(header.filename, "wb").write(header.data)`

    :param str vid_filepath: File path of a .vid file
    :return list of VidFile: List of unpacked file data and metadata
    """
        
    data = open(vid_filepath, "rb").read()
    num_files = int.from_bytes(data[:4], endianness)
    headers_raw = (
        data[4 + header_size * i:4 + header_size * (i + 1)]
        for i in range(num_files)
    )
    vid_files = list(map(VidFile, headers_raw))
    for i in range(len(vid_files)):
        start = vid_files[i].fileindex
        end = len(data) if i + 1 == num_files else vid_files[i + 1].fileindex
        vid_files[i].data = data[start:end]
    return vid_files
```
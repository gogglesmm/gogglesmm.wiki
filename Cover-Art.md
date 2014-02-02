Goggles Music Manager currently supports cover art in the following way:

* Embedded in the music file.
* Separate image file on disk.

***

**Embedded in the music file**

Currently Goggles Music Manager supports cover art embedded in the following formats:
* mp3 (id3v2 tags)
* flac (native picture block and id3v2 tag)
* mp4 (covr atom).
* ogg vorbis and opus([METADATA_BLOCK_PICTURE](http://wiki.xiph.org/VorbisComment#METADATA_BLOCK_PICTURE)). 

It can read embedded cover art in _jpeg_, _png_, _bmp_ or _gif_ format.
If no embedded image is found, it will look for a separate file on disk.

***

**Separate File**

Goggles Music Manager will look in the directory of the current playing track for the following filenames (in order of preference): 
* cover
* album
* albumart
* .folder 
* folder
* (any other image file) 

The following possible extensions are supported: _jpg_, _png_ _gif_ and _bmp_.
Minimal ELF x64 hello world written in hex editor.

Links `glibc` `puts` for helloing the world. Personally I think I used System V ABI, but whether that is actually System V ABI remains to be seen.

Writing comments as symbol entries / hex strings is very difficult! This binary appears to be very stripped, probably more stripped than a stripped binary. Sorry.

The actual remarks live in the `.hdb` debug database file. It's a plain JSON but you may also use [this hex editor](https://github.com/Scevenate/vscode-hexeditor-hdb) to load it.

Minimal ELF x64 hello world written in hex editor.

Links glibc `puts` with a custom lazy `.plt` procedure to hello the world.

Because writing comments as symbol entries / hex strings is very difficult, this binary appears to be very stripped, probably more stripped than a stripped binary.

To keep the file size managable, the entire program is in one AWX page. Also some sections overlap. Sorry.

The actual remarks live in the `.hdb` debug database next to it. It's plain JSON, but you can also use [this hex editor](https://github.com/Scevenate/vscode-hexeditor-hdb) to load it.

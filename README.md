Minimal ELF x64 hello world written in hex editor.

![tty](tty.png)

587 bytes; Still links glibc `puts` with a custom `.plt` procedure to hello the world.

To keep the file size managable, the entire program is in one RWX page. Also some sections overlap, and some load time configs have their memory runtime reused. Sorry.

This binary is very stripped, even more stripped than a stripped binary. The actual remarks live in the `.hdb` debug database next to it. It's a plain JSON, but you can also use [this hex editor](https://github.com/Scevenate/vscode-hexeditor-hdb) to load it:

![ide](ide.png)

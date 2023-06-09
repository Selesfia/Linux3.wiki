# chattr

[Reference](https://blog.gtwang.org/linux/how-to-make-file-immutable-on-linux-chattr-command/)

This is the list of the most commonly used attributes. <br>

a: written in apend only <br>
c: automatic compression <br>
A: do not update file access time <br>
C: disable copy-on-write <br>
d: such files are excluded when using dump <br>
i: files cannot be changed (immutable), cannot be written, deleted, created link files, etc <br>
s: secure deletion. When a file with this attribute set is deleted, the hard drive blocks that held the file data are overwritten with bytes containing zeroes. Note that this is not honored by the ext4 file system. <br>
S: when the content of the file is changed, immediately write to the hard disk synchronously (synchronous updates) <br>

`$ cd /tmp` <br>
`$ mkdir testdir` <br>
`$ cd testdir` <br>
`$ touch {a..d}` <br>
`$ cd ..` <br>
`$ ls -ld testdir` <br>
![](https://github.com/Selesfia/Linux3/blob/main/35.png) <br>

`$ lsattr` <br>
`$ chattr +i a` <br>
`$ lsattr a` <br>
![](https://github.com/Selesfia/Linux3/blob/main/36.png) <br>
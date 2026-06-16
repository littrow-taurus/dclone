# dclone  

A file system on the local machine becomes the clone of a file system in the cloud. Thus, it is possible to have a working environment that contains data and software, that can be used locally on many machines, provided their environments allows it.  

## Fundamentals  
SFS (Source File System): Source File System, as it is called, is what we consider to be the truth in the whole World for other file systems connected to it.  
IFS (Image File System): Image File System, is one of the file systems connected to (synchronized with) SFS. Theoricaly IFS shoud be exactly similar to SFS.  

As IFS and SFS are synchronized together it is impossible (forbidden) to work with two IFS at the same time. This means that the user can choose only ONE ISF to work with. This is made mounting the ISF. When an ISF is mounted SFS is notified to work only with that mounted ISF.

mount: Mount an ISF is the operation that defines which IFS is active and is actually synchronized with SFS (cf. Golden Rule).  
lock: During a mount operation, or while a sync is done whether ISF -> SFS or SFS -> IFS, SFS is locked. It is not possible to request a mount or a sync while SFS is locked.  


- [`doc\`](./doc/README.md): Documentation  
- [`image\`](./image/README.md): Images  
- [`src\`](./src/README.md): Sources  
- [`tst\`](./tst/README.md): Tests  

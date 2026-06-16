# dclone  

A file system on the local machine becomes the clone of a file system in the cloud. Thus, it is possible to have a working environment that contains data and software, that can be used locally on many machines, provided their environments allows it.  

## Fundamentals  
**SFS (Source File System)**: Source File System, as it is called, is what we consider to be the truth in the whole World for other file systems (IFS)connected to it. Nobody works directly in the SFS.  
**IFS (Image File System)**: Image File System, is one of the file systems connected to (synchronized with) SFS. Theoricaly IFS shoud be exactly similar to SFS (this is by far much more complicated).  
**Golden Rule**: As IFS and SFS updates each other it is impossible (forbidden) to work with two IFS at the same time. This means that the user can choose ONLY ONE ISF to work with. Defining which one of all ISF is used is called mounting the ISF. When an ISF is mounted it is updated with SFS once, and then from that moment, IFS shall update SFS as often as he wishes to do it. If IFS does not updates SFS, it does not updates the TRUTH (this is the black rule).  
**mount**: Mount an ISF is the operation that defines which IFS is active and is actually synchronized with SFS (cf. Golden Rule). **IMPORTANT NOTE**: When an IFS is mounted, first operation is to synchronized IFS from SFS as soon as possible. This can lead to modification of data in ISF, but in that case modified data are backuped (or not if configuration says so).  
**Black Rule**: Unmount can occur in two cases. Or, the user commands unmounting ISF, or the user mounts another ISF leading to unmounting the prior one. In any case, we can see unmounting can occur any time while SFS is not updated with latest data from ISF. So we understand there is no waranty of SFS beeing up to date with ISF.  

## Processes  
**IFS_ID**: Each IFS is granted a unique ID called IFS_ID. 

**sync**: Every time an ISF attempts a request, the process for that request (wether it finished successfully or not) is synced by a sync file on SFS. This sync file is stored in SFS in `.dclone/sync_${IFS_ID}`. This file can contains information about ongoing request.  
Synchronization of request is made as follow:  
1. sync process creates a new `.dclone/sync_${IFS_ID}` file on SFS.
2. We check `.dclone/sync_${IFS_ID}` is written.
3. if another `.dclone/sync_*` file is present on SFS, sync process resumes and the synced request too.
4. else the request is runned.
5. when the request is finished (successfully or not) the `.dclone/sync_${IFS_ID}` file is removed. NOTE: if not removed this file would block any other sync process. We need a tool to remove zombie syncs.

**mount**: Mounting is a synced process, thus it cannot run if another synced process is already running (see above). In case there are no synced process in the way, mount works as follow:  
1. If IFS does not already have an IFS_ID one is created ans listed in `.dclone/IFS_list` on SFS. NOTE: This behaviour leads a mount to remove the former mounted IFS. This can be restricted by configuration.  
2. File `.dclone/mount` is updated with IFS_ID.  
3. We check `.dclone/mount` contains IFS_ID.  
4. We update IFS with SFS doing backups in IFS if files are modified.  

**update**: The more we update SFS the better it is for SFS (but not for the machine). It is a synced process that consists in copying ISF to SFS **ONLY if IFS_ID is identical to what is written in `.dclone/mount`**.  

## Project
- [`doc\`](./doc/README.md): Documentation  
- [`image\`](./image/README.md): Images  
- [`src\`](./src/README.md): Sources  
- [`tst\`](./tst/README.md): Tests  

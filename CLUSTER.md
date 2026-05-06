`ssh -X arandacm@penfield.inb.unam.mx` <br>
`ssh -X arandacm@milagros.inb.unam.mx` <br>
`ssh -X arandacm@172.24.220.141` <br>

Cluster path:
`arandacm@penfield.inb.unam.mx:/misc/milagros2/arandacm/`

`scp <from> <to>` – download/upload data

`rsync -ravz --copy-links <from> <to>` - Synchronizes data, best for multiple files

`--ignore-existing` - don't update existing files

`--exclude 'file.txt'` - exclude certain files/paths

Note:
Downloads folder can't be accessed. 
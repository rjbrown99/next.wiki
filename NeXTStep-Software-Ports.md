**Porting Software to NeXTStep**

This is the order in which I compile, patch, and install software on a NeXTStep 3.3 installation. Since the OS has a maximum of a 2GB partition size (and I'm using a SCSI2SD for my drive), I have a series of 2GB partitions mounted as /storage1, /storage2, and so forth. In my case I install all compiled software to /storage2/opt as an installation path to avoid cluttering up the primary filesystem and running out of space.

1. Add /storage2/opt/bin to /.cshrc

2. Compile uname from this repository.
* Edit the Makefile to change DESTDIR to something, in my case /storage2/opt
* make ; make install
* Test that it works via uname -a





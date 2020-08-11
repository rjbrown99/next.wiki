**Porting Software to NeXTStep**

This is the order in which I compile, patch, and install software on a NeXTStep 3.3 installation. Since the OS has a maximum of a 2GB partition size (and I'm using a [SCSI2SD](http://www.codesrc.com/mediawiki/index.php/SCSI2SD) for my drive), I have a series of 2GB partitions mounted as /storage1, /storage2, and so forth. In my case I install all compiled software to /storage2/opt as an installation path to avoid cluttering up the primary filesystem and running out of space.

This assumes that NeXTStep user and developer are installed with all available patches.

1. Add /storage2/opt/bin to /.cshrc

2. Compile uname from this repository.
   * Edit the Makefile to change DESTDIR to something, in my case /storage2/opt
   * make ; make install
   * Test that it works via uname -a

3. [sed](https://ftp.gnu.org/gnu/sed/) 3.02
   * configure --prefix=/storage2/opt
   * make install

4. [fileutils](https://ftp.gnu.org/old-gnu/fileutils/) 3.16
   * configure --prefix=/storage2/opt
   * make install

5. [make](https://ftp.gnu.org/pub/gnu/make/) 3.76
   * configure --prefix=/storage2/opt
   * make install

6. [m4](https://ftp.gnu.org/pub/gnu/m4/) 1.4.1
   * configure --prefix=/storage2/opt
   * make install

7. [textutils](http://ftp.auckland.ac.nz/gnu/textutils/) 1.22
   * ./configure --prefix=/storage2/opt
   * make install

8. [bash](https://ftp.gnu.org/pub/gnu/bash/) 2.03
   * ./configure --prefix=/storage2/opt
   * make install

9. [grep](https://ftp.gnu.org/pub/gnu/grep/) 2.3
    * ./configure --prefix=/storage2/opt
    * make install

10. [perl](https://www.cpan.org/src/5.0/) 5.005_04
    * <for OpenStep i386, edit hints/next_4.sh and uncomment the line starting with 'optimize', and add the line archs='i386'>
    * ./Configure -Dprefix=’/storage2/opt’  (default answers)
    * make; make test
    * make install

11. [autoconf](https://ftp.gnu.org/pub/gnu/autoconf/) 2.53
    * configure --prefix=/storage2/opt
    * make install

12. [gawk](https://ftp.gnu.org/pub/gnu/gawk/) 3.0.6
    * configure --prefix=/storage2/opt
    * make install

13. [termcap](https://ftp.gnu.org/pub/gnu/termcap/) 1.3.1
    * configure --prefix=/storage2/opt
    * make install

14. [automake](https://ftp.gnu.org/pub/gnu/automake/) 1.4-p6
    * configure --prefix=/storage2/opt
    * make install

15. [openssl](https://ftp.openssl.org/source/old/0.9.x/) 0.9.6m
    * ./config --prefix=/storage2/opt –openssldir=/storage2/opt/openssl
    * make install

16. [patch](https://ftp.gnu.org/pub/gnu/patch/) 2.5.9
    * configure --prefix=/storage2/opt
    * make install

17. [bash](https://ftp.gnu.org/pub/gnu/bash/) 2.05b (patched with all available)
    * patch -p0 < ../bash205b-001 (run each time for 001 through 013)
    * bash ./configure --prefix=/storage2/opt
    * make install

18. [libiconv](https://ftp.gnu.org/pub/old-gnu/libiconv/) 1.6.1
    * configure --prefix=/storage2/opt
    * make install

19. [m4](https://ftp.gnu.org/pub/gnu/m4/) 1.4.4
    * configure --prefix=/storage2/opt
    * make install

20. [zlib](https://zlib.net/fossils/) 1.2.8
    * configure --prefix=/storage2/opt
    * make install

21. [bison](https://ftp.gnu.org/pub/gnu/bison/) 1.875
    * ./configure --prefix=/storage2/opt
    * make install

22. [flex](http://ftp.auckland.ac.nz/gnu/non-gnu/flex/) 2.5.4a
    * configure --prefix=/storage2/opt
    * make install

23. [findutils](https://ftp.gnu.org/pub/gnu/findutils/) 4.1 (not one of the dot releases)
    * configure --prefix=/storage2/opt
    * make install

24. [wget](https://ftp.gnu.org/pub/old-gnu/wget/) 1.4.5
    * configure --prefix=/storage2/opt
    * make install

25. [pcre](https://sourceforge.net/projects/pcre/files/pcre/3.4/) 3.4
    * configure --build=next --prefix=/storage2/opt
    * make install

26. [sh-utils](https://ftp.gnu.org/pub/old-gnu/sh-utils/) 1.16
    * configure --prefix=/storage2/opt
    * make install

27. [libtool](https://ftp.gnu.org/pub/gnu/libtool/) 1.3.5
    * configure --prefix=/storage2/opt
    * make install

28. [openssh](https://ftp.openbsd.org/pub/OpenBSD/OpenSSH/portable/) 3.4p1
    * configure --prefix=/storage2/opt --with-zlib=/storage2/opt --sysconfdir=/etc/ssh --with-md5-passwords --with-privsep-path=/var/empty --with-privsep-user=sshd --with-ipv4-default --without-shadow
    * make install

29. [screen](https://ftp.gnu.org/pub/gnu/screen/) 3.7.6
    * configure --prefix=/storage2/opt
    * make install
    * cp ./etc/etcscreenrc /storage2/opt/etc/screenrc
    * cat ./terminfo/screencap >> /etc/termcap

30. [gcc](https://ftp.gnu.org/pub/gnu/gcc/) 2.8.1
    * configure --prefix=/storage2/opt --enable-languages='c,objc,c++,f77' --disable-shared --disable-threads --enable-cpp
    * make CFLAGS='-O' LIBCFLAGS='-g -O2' LIBCXXFLAGS='-g -O2 -fno-implicit-templates' bootstrap
    * make install

31. [gettext](https://ftp.gnu.org/pub/old-gnu/gettext/) 0.10.37
    * configure --prefix=/storage2/opt
    * make install

32. [gcc](https://ftp.gnu.org/pub/gnu/gcc/) 2.95.3 (with patch from this github repo)
    * patch -p1 < ../[gcc-2.95.3.next.patch](https://github.com/rjbrown99/next/tree/master/gcc-2.95.3)
    * configure --prefix=/storage2/opt --enable-languages='c,objc,c++,f77' --disable-shared --disable-threads --enable-cpp
    * make CFLAGS='-O' LIBCFLAGS='-g -O2' LIBCXXFLAGS='-g -O2 -fno-implicit-templates' bootstrap
    * make install
    * cd /storage2/opt/lib/gcc-lib/m68k-next-nextstep3/2.95.3
    * patch -p0 < /storage2/src/[gcc.2.95.3.specs.patch](https://github.com/rjbrown99/next/blob/master/gcc-2.95.3/gcc.2.95.3.m68k.specs.patch)

33. [glib](https://ftp.gnome.org/pub/gnome/sources/glib/1.2/) 1.2.10
    * bash ./configure --prefix=/storage2/opt
    * make install

34. [make](https://ftp.gnu.org/pub/gnu/make/) 3.80
    * bash ./configure --prefix=/storage2/opt
    * make install

35. [sed](https://ftp.gnu.org/pub/gnu/sed/) 4.1
    * bash ./configure --prefix=/storage2/opt
    * make install

36. [pkgconfig](https://pkg-config.freedesktop.org/releases/) 0.3.0
    * bash ./configure --prefix=/storage2/opt
    * make install

37. [unzip](https://sourceforge.net/projects/infozip/files/UnZip%205.x%20and%20earlier/5.52/) 5.52
    * cp unix/Makefile .
    * vi Makefile (change prefix to /storage2/opt)
    * make next3x


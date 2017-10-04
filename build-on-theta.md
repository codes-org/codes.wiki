# Building and Running CODES on Theta

* Build DUMPI as follows

`./configure --enable-libdumpi --enable-libundumpi --prefix=dumpi/install CC=cc CXX=CC CFLAGS=-g -O0 -DMPICH_SUPPRESS_PROTOTYPES=1 -DHAVE_PRAGMA_HP_SEC_DEF=1`

make && make install

*  Unload the following module because it conflicts with CODES autoconf
`module unload atp`

* Force compilers to dynamic link

`export LDFLAGS=-dynamic`

* Configure ROSS like this:

`ARCH=x86_64 CC=cc CXX=CC cmake -DCMAKE_INSTALL_PREFIX=/home/carns/working/install-theta ../`

make && make install

* Configure codes like this. Set PKG_CONFIG_PATH to point at the location of ROSS and Darshan installation.  The important things here more generally are the CC, CXX, and --host settings.  The --host setting forces it to cross compile:

```
../configure --prefix=/install/directory LDFLAGS=-dynamic
CC=cc CXX=CC PKG_CONFIG_PATH=dev/ROSS/lib/pkgconfig:/soft/perftools/darshan/darshan-3.1.4/lib/pkgconfig --with-dumpi=dumpi/install --host=x86_64-linux
```

make && make install

make tests
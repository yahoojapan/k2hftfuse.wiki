# Building [![To Japanese](../wiki/images/en.png)](Build_jpn)
The build method for K2HFTFUSE and K2HFTFUSESVR is explained below.

1. Install prerequisites before compiling
 - Debian / Ubuntu

 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config libssl-dev libyaml-dev libfuse-dev
 ```

 - Fedora / CentOS

 ```
$ sudo yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool openssl-devel libyaml-devel fuse fuse-devel
 ```

1. Clone source codes from Github

 ```
$ git clone git@github.com:yahoojapan/k2hftfuse.git
$ cd k2hftfuse
$ git submodule update --init --recursive
$ git clone --recursive git://github.com/yahoojapan/fullock
$ git clone --recursive git://github.com/yahoojapan/k2hash
$ git clone --recursive git://github.com/yahoojapan/chmpx
$ git clone --recursive git://github.com/yahoojapan/k2htp_dtor
 ```

1. Building and installing FULLOCK

 ```
$ cd fullock
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing K2HASH

 ```
$ cd k2hash
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing CHMPX

 ```
$ cd chmpx
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing K2HTPDTOR

 ```
$ cd k2htp_dtor
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing K2HFTFUSE

 ```
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```
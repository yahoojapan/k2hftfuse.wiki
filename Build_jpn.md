# ビルド方法 [![To English](../wiki/images/jp.png)](Build)
K2HFTFUSE、およびK2HFTFUSESVRをビルドする方法を説明します。

1. 事前環境
 - Debian / Ubuntu
 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config libssl-dev libyaml-dev libfuse-dev
 ```
 - Fedora / CentOS
 ```
$ sudo yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool openssl-devel libyaml-devel fuse fuse-devel
 ```

1. clone
 ```
$ git clone git@github.com:yahoojapan/k2hftfuse.git
$ cd k2hftfuse
$ git submodule update --init --recursive
$ git clone --recursive git://github.com/yahoojapan/fullock
$ git clone --recursive git://github.com/yahoojapan/k2hash
$ git clone --recursive git://github.com/yahoojapan/chmpx
$ git clone --recursive git://github.com/yahoojapan/k2htp_dtor
 ```

2. ビルド、インストール：FULLOCK
 ```
$ cd fullock
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

3. ビルド、インストール：K2HASH
 ```
$ cd k2hash
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

4. ビルド、インストール：CHMPX
 ```
$ cd chmpx
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

5. ビルド、インストール：K2HTPDTOR
 ```
$ cd k2htp_dtor
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

6. ビルド、インストール：K2HFTFUSE
 ```
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

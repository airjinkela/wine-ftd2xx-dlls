# Ftd2xx driver for Wine dll lib

### How to use
```BASH
git clone https://gitlab.winehq.org/wine/wine 
git clone https://github.com/airjinkela/wineftd2xxdlls

cd wine

cp -r ../wineftd2xxdlls/ftd2xx ./dlls
git apply ../wineftd2xxdlls/*.patch

./configure --disable-tests --enable-build-id --enable-archs=x86_64,i386

make

make install
```

## Reference Projects
[https://github.com/brentr/wineftd2xx](https://github.com/brentr/wineftd2xx)

## Third Party Lib
https://ftdichip.com/drivers/d2xx-drivers/

[libftd2xx.a(x86_64 v1.4.34)](https://ftdichip.com/wp-content/uploads/2025/11/libftd2xx-linux-x86_64-1.4.34.tgz)

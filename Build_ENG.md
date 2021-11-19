# **Getting Started** #
ossNacClient supports open OS 3 companies (Gooroom OS, Hamonikr OS, TMAX OS).

## **dependency packages** ##
The basic development environment uses Ubuntu18.04, and before starting, install the packages with dependencies as follows.

```bash
sudo apt install cmake
sudo apt install libgtk-3-dev
sudo apt install libwebkit2gtk-4.0-dev
sudo apt install libssl-dev
```

When running on TMAX OS HE version, please install the following dependency packages additionally.

Additional dependency packages can be downloaded from [here] (https://github.com/HuneOpenUp/ossFileTransferClient/tree/master/dependency/tmax).

```bash
cd dependency/tmax
sudo dpkg -i *.deb
```

## **build** ##
```bash
git clone https://github.com/HuneOpenUp/ossNacClient.git

cd ossNacClient/src

mkdir ./build
cd ./build
cmake -DCMAKE_BUILD_TYPE=Debug ..

make -j 4

./bin/nacclient
```

## **Release Build** ##
```bash
rm -rf ./build
mkdir ./build
cd ./build
cmake..

make -j 4
```

## ** installation ** ##
make install is in preparation.

Each installation location of the client is as follows.

```
executable file
/usr/bin/nacclient
Settings and Resources
/etc/ionenac/client.ini
/etc/ionenac/string_resource.ini
```
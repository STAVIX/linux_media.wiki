Welcome to wiki!Stavix latest News and new product you can find here http://www.stavix.cn 
For more than one card running on the same computer, see https://github.com/STAVIX/Multi-Cards-Usage.git

# **Stavix user guide**
## **Note**
 If you are a newly installed system(ubuntu 18.04 or above) and install this drive for the first time, you need to prioritize the following library files
```
sudo apt-get install gcc
sudo apt-get install patchutils
sudo apt-get install libproc-processtable-perl
```
## **Firmware**
```
git clone https://github.com/STAVIX/Stavix-tuner-firmware

sudo cp Stavix-tuner-firmware/* /lib/firmware/
```
## **Downloading**
```
git clone https://github.com/STAVIX/media_build.git

git clone --depth=1 https://github.com/STAVIX/linux_media.git -b latest ./media
```
## **Driver install and building**
```
cd media_build

make dir DIR=../media

make distclean

make allyesconfig

make -j8

sudo make install

sudo reboot
```
## **Upgrading sources and re-installing**
```
~ $ cd media

~/media $ git remote update

~/media $ git pull

~/media $ cd ../media_build

~/media_build $ git remote update

~/media_build $ git pull

~/media_build $ make

~/media_build $ sudo make install

(now you can reboot or unload/reload modules manually:)

~/media_build $ sudo reboot
```
## **Install dvblast and vlc**
```
sudo apt-get install dvblast

sudo apt-get install vlc
```
## **Install mumudvb**
```
apt-get install git subversion make gcc libtool gettext dvb-apps

git clone https://code.videolan.org/videolan/libdvbcsa.git

sudo apt-get install dh-autoreconf

cd libdvbcsa

./bootstrap

sudo ./configure --prefix=/usr

sudo make

sudo make install

cd ..

git clone git://github.com/braice/MuMuDVB.git

cd MuMuDVB

autoreconf -i -f

./configure --prefix=/usr --enable-cam-support --enable-scam-support

make

sudo make install
```
## **FAQ**

If you build fails with the message
Can't locate Proc/ProcessTable.pm in @INC (you may need to install the Proc::ProcessTable module)

sudo apt-get install libproc-processtable-perl

If you find module load errors like "module has wrong symbol version", this means that there still are old modules from your previous Media Tree installation (usually duplicated modules in two different places).

sudo rm -rf /lib/modules/ $(uname -r) /kernel/drivers/media/*

thank you!
This guide will cover building the Pyblish prerequisites on Ubuntu 14.04, other distributions are expected to be similar.

<br>
<br>
<br>


### Building

> Unfinsihed, check the date at the top and come back later if (unless it's been several months, in which case remind @mottosso).

Pyblish is a framework written in and for Python 2.7 and PyQt5, so we'll need to get a hold of these for the current platform.

```bash
# Dependencies
sudo apt-get update
sudo apt-get install git build-essential python-dev -y

# Prepare build directory
mkdir pyqt
cd pyqt

# Install Qt
sudo apt-add-repository ppa:beineri/opt-qt542-trusty -y
sudo apt-get update
sudo apt-get install wget qt-latest -y

# Setup the environment for Qt, and add it to startup
. /opt/qt54/bin/qt54-env.sh
echo . /opt/qt54/bin/qt54-env.sh >> ~/.profile

# Build PyQt
wget https://github.com/pyqt/python-qt5/releases/download/0.2.0/sip-4.17.tar.gz
wget https://github.com/pyqt/python-qt5/releases/download/0.2.0/PyQt-gpl-5.4.1.tar.gz
tar -xf sip-4.17.tar.gz
tar -xf PyQt-gpl-5.4.1.tar.gz

cd sip-4.17
python configure.py
make
sudo make install

cd ../PyQt-gpl-5.4.1
python configure.py --confirm-license
make
sudo make install

# Cleanup
cd ..
```

- Next: [[Installation]]
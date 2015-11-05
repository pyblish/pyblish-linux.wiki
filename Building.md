This guide will cover building Pyblish on Ubuntu 14.04, other distributions are expected to be similar.

<br>
<br>
<br>

# Prerequisities

If none of the above pre-compiled alternatives are a good fit for you, here's what you need in order to install Pyblish X.

1. [Python 2.7](https://www.python.org)
1. [Git](http://git-scm.com/download)
1. [PyQt5](https://www.riverbankcomputing.com/software/pyqt/download5)

Pyblish is a framework written in and for Python 2.7, as such you will need Python 2.7 installed on your computer. The Pyblish front-end, called Pyblish QML, is written in PyQt5. Git is merely required for pulling and updating Pyblish repositories, you may also download it manually.

<br>
<br>
<br>

### Building

> The following is untested and in progress.

You are expected to handle the installation and configuration of Python and Git, but PyQt can easily get complex so here's a quick starter for how to go about it on Ubuntu 14.04.

```bash
# Prepare build directory
mkdir pyqt
cd pyqt

# Install Qt
sudo apt-add-repository ppa:beineri/opt-e.qt54-trusty && sudo apt-get update
sudo apt-get install wget qt-latest qtcreator-latest -y

# Setup the environment for Qt, and add it to startup
. /opt/qt54/bin/qt54-env.sh
echo . /opt/qt54/bin/qt54-env.sh >> ~/.profile

# Build PyQt
wget https://github.com/pyqt/python-qt5/releases/download/0.2.0/sip-4.17.tar.gz
wget https://github.com/pyqt/python-qt5/releases/download/0.2.0/PyQt-gpl-5.4.1.tar.gz
tar -xf sip-4.17.tar.gz
tar -xf PyQt-gpl-5.4.1.tar.gz
cd sip-4.17
python configure.py && make && sudo make install
cd ../PyQt-gpl-5.4.1
python configure.py -y && make && sudo make install

# Cleanup
cd ..
```
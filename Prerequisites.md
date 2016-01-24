This guide will cover building the Pyblish prerequisites on Ubuntu 14.04, other distributions are expected to be similar.

<br>
<br>
<br>


### 1. Installing the prerequisites

Pyblish is a framework written in and for Python 2.7 and PyQt5, so we'll need to get a hold of these for your platform.

<br>

##### 1.1. The short way

Run [this][1] in your shell.

```bash
curl -L https://gist.githubusercontent.com/mottosso/f9242dc908986b1447d9/raw/54146d21d116f2dd5d7b7eff1526c0c7ad52f03d/install.sh | bash
```

[1]: https://gist.github.com/mottosso/f9242dc908986b1447d9

<br>

##### 1.2. The long way

This method is identical, but can be helpful if any of the steps fail or if you are curious about what exactly it is you are meant to run on your machine.

```bash
# Dependencies
sudo apt-add-repository ppa:beineri/opt-qt551-trusty -y && \
     sudo apt-get update && \
     sudo apt-get install \
        git \
        libgl1-mesa-dev \
        build-essential \
        python-dev \
        wget \
        qt-latest -y

# Setup the environment for Qt, and add it to startup
. /opt/qt55/bin/qt55-env.sh && \
    echo . /opt/qt55/bin/qt55-env.sh >> ~/.profile

# Build PyQt
SIP=http://sourceforge.net/projects/pyqt/files/sip/sip-4.17/sip-4.17.tar.gz
PYQT=http://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.5.1/PyQt-gpl-5.5.1.tar.gz

mkdir pyqt && \
    cd pyqt && \
    wget $SIP && wget $PYQT && \
    tar -xf sip-4.17.tar.gz && \
    tar -xf PyQt-gpl-5.5.1.tar.gz

cd sip-4.17 && \
    python configure.py && \
    make && \
    sudo make install && \
    cd ..

cd PyQt-gpl-5.5.1 && \
    python configure.py --confirm-license && \
    make && \
    sudo make install && \
    cd ..
```

<br>

### 2. Test

To make sure it all went as it should have, try this in your `python` interpreter.

```python
import sys
from PyQt5 import QtWidgets
app = QtWidgets.QApplication(sys.argv)
button = QtWidgets.QPushButton("Hello")
button.setFixedSize(400, 400)
button.show()
app.exec_()
```
- Next: [[Installation]]
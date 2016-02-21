![image](https://cloud.githubusercontent.com/assets/2152766/6998101/5c13946c-dbcd-11e4-968b-b357b7c60a06.png)

Before installing Pyblish, make sure you have the prerequisites.

- Git
- Python 2.x
- PyQt5.4+

For help with building and installing these, see [[Prerequisites]].

<br>
<br>

### Install

Installation is done by cloning the cross-platform distribution of Pyblish and appending it to your path.

```bash
git clone https://github.com/pyblish/pyblish.git --recursive
export PYTHONPATH=$PWD/pyblish/pythonpath:$PYTHONPATH
```

<br>

### Test

Once done, you should have no issues running the following.

```bash
python -m pyblish_tray
```

<br>

### Persist

The above command is designed to run at start-up of any machine meant to run Pyblish.

```bash
echo export PYTHONPATH=$(pwd)/pyblish/pythonpath:\$PYTHONPATH >> ~/.profile
echo python -m pyblish_tray >> ~/.profile
```

<br>

### Help

If anything comes to mind, here are some resources for you to consider.

- [Forums][forums]
- [Chat][chat]

[chat]: https://gitter.im/pyblish/pyblish
[forums]: http://forums.pyblish.com
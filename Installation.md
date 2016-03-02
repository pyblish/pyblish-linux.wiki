Before installing Pyblish, make sure you have the prerequisites.

- Git
- Python 2.7
- PyQt5.4+

For help with building and installing these, see [[Prerequisites]].

<br>
<br>
<br>

### Install

Installation is done by cloning the cross-platform distribution of Pyblish and appending it to your path.

```bash
git clone https://github.com/pyblish/pyblish.git
export PYTHONPATH=$(pwd)/pyblish/pythonpath:$PYTHONPATH
```

<br>
<br>
<br>

## Integrations

Each integration is included in this distribution, but must be set-up individually.

If you have control over how applications are started, you can add the following environment variables to integrate Pyblish from the outside. Add each **Path** to the corresponding **Environment Variable** *before* launching the application.

Each path is prefixed with `pyblish/integrations`.

| Integration | Path       | Environment Variable
|-------------|------------|---------------------
| **Maya**    | `/maya`    | `PYTHONPATH`
| **Nuke**    | `/nuke`    | `NUKE_PATH`
| **Houdini** | `/houdini` | `HOUDINI_PATH`
| **Hiero**   | `/hiero`   | `HIERO_PLUGIN_PATH`

For example, to install Pyblish into Autodesk Maya, you can.

```bash
$ export PYTHONPATH=/path/to/pyblish/integrations/maya
```

<br>
<br>
<br>

### Test

Once done, you should have no issues running the following.

```bash
python -m pyblish_qml
```

<br>

### Persist

The above command is designed to run at start-up of any machine meant to run Pyblish.

```bash
echo export PYTHONPATH=$(pwd)/pyblish/pythonpath:\$PYTHONPATH >> ~/.profile
echo python -m pyblish_qml >> ~/.profile
```

<br>

### Help

If anything comes to mind, here are some resources for you to consider.

- [Forums][forums]
- [Chat][chat]

[chat]: https://gitter.im/pyblish/pyblish
[forums]: http://forums.pyblish.com
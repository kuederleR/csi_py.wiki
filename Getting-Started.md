This page will help you get started with collecting WiFi CSI data with python. Before following this guide, make sure you have configured a CSI transmitter and receiver using one of the following guides:
- [MacOS Setup](https://github.com/kuederleR/CSIModule/wiki/ESP32-WiFi-CSI-Device-Configuration-%7C-MacOS)


## Setting Up the Python Environment
When using Python, it is often best to setup a virtual environment to isolate your dependencies. To do this in a new project directory, run the following command:
```bash
python3 -m venv .venv
```

This will create a python virtual environment in the `.venv` directory. To use this environment source the activation script. You should do this every time you use the python environment in the terminal, or your IDE may activate this automatically (VS Code with the python extension does):
```bash
. ./.venv/bin/activate
```

## CSI-Py Installation
Install the `csi-py` python package to make collecting csi data easier.
```bash
pip install csi-py
```


## Using `csi-py` to collect CSI data

TODO
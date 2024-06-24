This assumes
- the chiller repository is checked out into ~/chiller
- the environment is Linux

Make sure tox package is installed
```
sudo apt -y install python3-pytest tox

```

Prepare environment (this is temporary, need to change)
```
mkdir ~/run/chiller_api
cd ~/run/chiller_api
python3 -m venv .venv
. .venv/bin/activate
pip3 install pytest
pip3 install -r ~/chiller/api/requirements.txt
pip3 install -r ~/chiller/api/test-requirements.txt
deactivate
```
Note that it is important to install pytest and tox through pip3 while in a virtual environment so that it will use the proper python3 path.  Type `which python3` while in a virtual environment to see what I mean.

Run API server
```
. ~/run/chiller_api/.venv/bin/activate
cd ~/chiller/api
python3 -m chiller_api
```

Run unit tests
```
cd ~/chiller/api/chiller_api/tests
pytest > pytest.out
```
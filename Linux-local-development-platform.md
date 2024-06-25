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

Set up github remote authentication.
We can do this with access tokens or ssh keys.  This will describe how to use fine-grained access tokens.
1. Install the github CLI with `apt-get install -y gh`  
2. Create a fine-grained access token and copy it into clipboard
3. In Linux shell, type `gh auth login`.  It will take you through an interactive process to add the token
4. In Linux shell, type `gh auth setup-git`
Now you can use the token during HTTPS authentication (e.g., when typing `git push -u origin main`)

To run Swagger Editor on local windows machine:
```
docker run -p 80:8080 -e URL="https://raw.githubusercontent.com/lago-morph/chiller/main/chiller_api.yaml" swaggerapi/swagger-editor
```
Then it is accessible at [http://localhost](http://localhost)
Can also run this "detached" with the `-d` argument.  If you detach it, then it is killed by running `docker ps` to find the container ID, then `docker kill <container ID>`.

This assumes
- the chiller repository is checked out into ~/chiller
- the environment is Linux

There are two unit test environments
- chiller_api - service development, local sqlite3 database
- chiller_frontend - front end pages, sdk calls to api monkeypatched

There are two integration test environments
- chiller_sdk - integration between generated SDK and chiller_api
- chiller_frontend - test of front end with api back-end

These will be expanded later when a separate database component is added

A python virtual environment using the venv module is created for each group.  This remaps the commands python3 and pip (among others) to a wrapper in the virtual environment.  Any Python packages installed are installed under the virtual environment.  The virtual environments are stored in the directory `~/run/<envname>`, e.g., `~/run/chiller_api` for the chiller_api component.  The examples below use chiller_api, but substitute the environment name for each.
To create venv:
```
mkdir ~/run/chiller_api
cd ~/run/chiller_api
python3 -m venv .venv
```
To activate the venv:
```
. ~/run/chiller_api/.venv/bin/activate
```
To deactivate, type in a shell `deactivate`.

When I do this again I should use a descriptive name instead of ".venv" so that the way it modifies my shell prompt is more useful.


After activating an environment, install dependent packages.  These should be stored in the relevant subdirectory in the "requirements.txt" and "test-requirements.txt" files.  E.g., for chiller API:
```
. ~/run/chiller_api/.venv/bin/activate
pip3 install -r ~/chiller/api/requirements.txt
pip3 install -r ~/chiller/api/test-requirements.txt
```
Note that it is important to install pytest and tox through pip3 while in a virtual environment so that it will use the proper python3 path.  Type `which python3` while in a virtual environment to see what I mean.  Pytest can be flaky, and may require multiple activate/deactivate cycles, plus possibly installing it via pip under the venv, to get it to pick up all the packages installed in the venv.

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

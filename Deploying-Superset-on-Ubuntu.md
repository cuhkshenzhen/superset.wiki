[Superset](https://github.com/airbnb/superset) is a web-based data visualization studio written in Python. It could be a very handy playground to play around data on hand.

## Installation
Suppose you already have a Ubuntu AWS EC2 instance deployed.
Make sure your packages are all up-to-date.

Follow the [instruction here](http://airbnb.io/superset/installation.html#superset-installation-and-initialization).

```shell
sudo apt-get install build-essential libssl-dev libffi-dev python-dev python-pip libsasl2-dev libldap2-dev

virtualenv venv
. ./venv/bin/activate

# Install superset
pip install superset

# Create an admin user
fabmanager create-admin --app superset

# Initialize the database
superset db upgrade

# Load some data to play with
superset load_examples

# Create default roles and permissions
superset init

# Start the web server on port 8088
superset runserver -p 8088

# To start a development web server, use the -d switch
# superset runserver -d
```

Note that when you try ``pip install superset`` in a memory-limited instance, you make encounter ``MemoryError`` problem, since ``pip`` tries to load the whole package before caching. In this case, use ``pip install --no-cache-dir superset`` to prevent ``pip`` from doing so.

Here is my ```.zsh_history```:

```shell
(venv) ➜  ubuntu cat ~/.zsh_history 
: 1480489337:0;sudo apt-get install build-essential libssl-dev libffi-dev python-dev python-pip libsasl2-dev libldap2-dev
: 1480489372:0;pip install virtualenv
: 1480489381:0;pip install --upgrade setuptools pip
: 1480489392:0;virtualenv venv
: 1480489413:0;. ./venv/bin/activate
: 1480489423:0;pip install superset
: 1480489507:0;pip install superset --no-cache-dir
: 1480489873:0;fabmanager create-admin --app superset
: 1480490034:0;superset db upgrade
: 1480490049:0;superset load_examples
: 1480490150:0;superset runserver -p 80
```

Note that I forgot to run ```superset init``` during the setup process. You can run it even after adding several users without loss of user info.
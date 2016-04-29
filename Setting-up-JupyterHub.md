
These instructions detail how the metoffice.continuum.io JupyterHub server was configured.

## Installing JupyterHub

JupyterHub requires Python3 to run so it is installed with ``pip3``.

```bash
pip3 install jupyterhub
```

In order to use a Python 2 environment, it is necessary to setup a Python 2 kernel for Jupyter. Geoviews and HoloViews are Python 2 and 3 compatible so this is not necessary if you wish to use Python 3 exclusively.

```bash
conda create -n ipykernel_py2 python=2 ipykernel
source activate ipykernel_py2    # On Windows, remove the word 'source'
python -m ipykernel install --user
```

More information on installing Python kernels can be found on [this page](https://ipython.readthedocs.io/en/latest/install/kernel_install.html).

Now geoviews/cube_explorer can be installed in the normal way into the newly created conda environment (``ipykernel_py2`` in the example above).

## Running JupyterHub

Once the conda environment is ready, it is possible to run ``jupyterhub``. I found it useful to run ``jupyterhub`` in a screen session (which can be resumed later using ``screen -r``):

```
screen
```

To use the default PAM authentication system (i.e Unix user/password credentials) it is necessary to run jupyterhub as root:

```
sudo jupyterhub
```

The policy for adding new users will vary but on a simple system (e.g an AWS node dedicated to JupyterHub) the following is sufficient:

```bash
sudo adduser --system jupyterhub_user
```

Information about authentication with JupyterHub may be [found here](http://jupyterhub.readthedocs.io/en/latest/howitworks.html).


## OAuth Authentication

For GitHub OAUTH authentication, the appropriate [authenticator is needed]( https://github.com/jupyterhub/oauthenticator). There are instructions in the README but the basics instructions are repeated here for completeness:

```bash
pip3 install oauthenticator
```

Generate the ``jupyterhub_config.py`` file where you want to run ``jupyterhub`` using:

```bash
jupyterhub --generate-config
```

Edit this file to register the authenticator:

```python
import os

c.JupyterHub.authenticator_class = 'oauthenticator.GitHubOAuthenticator'

c.GitHubOAuthenticator.oauth_callback_url = os.environ['OAUTH_CALLBACK_URL']
c.GitHubOAuthenticator.client_id = os.environ['GITHUB_CLIENT_ID']
c.GitHubOAuthenticator.client_secret = os.environ['GITHUB_CLIENT_SECRET']
```

Next the necessary environment variables need to be defined. The first of these is the callback_url which will depend on the domain name. In this case it was:

```
http://metoffice.continuum.io:8000/hub/oauth_callback
```

Now to set up OAUTH with Github, log into your GitHub account, go to your ``Settings`` and then to ``OAuth applications``. Now click on the ``Developer applications`` tab and then ``Register New Application``.

For this particular JupyterHub server the following entries were used:

```
Application name: Cube-explorer JupyterHub
Homepage URL: http://metoffice.continuum.io:8000/
Application description: JupyterHub for [cube-explorer](https://github.com/CubeBrowser/cube-explorer)
Authorization callback URL: http://metoffice.continuum.io:8000/hub/oauth_callback
```

Creating this application generates a ``Client ID`` and a ``Client Secret``. These secret strings are then passed in as environment variables into ``jupyterhub`` as follows:

```bash
sudo OAUTH_CALLBACK_URL='http://metoffice.continuum.io:8000/hub/oauth_callback' GITHUB_CLIENT_ID='3axxxxxxxxxxxxxxxx37' GITHUB_CLIENT_SECRET='efxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx77' jupyterhub
```

## Adding OAuth Users

Even with OAuth, new JupyterHub users need a working directory in ``\home``. To share resources, we also added a ``share`` directory that was symbolically linked into each users home directory.

The following was found to work in order to add a new user with GitHub username ``jupyterhub_user``:

```bash
sudo adduser jupyterhub_user
cd jupyterhub_user
sudo ln -s ../share share
```
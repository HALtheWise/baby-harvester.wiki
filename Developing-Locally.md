# Installation
## Getting the code
The code can all be cloned from this repository into an arbitrary directory on your machine. Future commands will run from that directory.

## Pipenv
In the root of the cloned directory
```
pipenv install
```

## Chromedriver
Your machine needs a working installation of Chrome or Chromium. If you don't have that, follow the instructions [here](https://support.google.com/chrome/answer/95346?co=GENIE.Platform%3DDesktop&hl=en).

We’ll also need to install and configure chromedriver. Find the version for your OS and architecture [here](https://sites.google.com/a/chromium.org/chromedriver/downloads), make it executable, and place it somewhere on your PATH.

## Environment secrets
Copy the `env.template` file to `env.local`, and make any changes needed by your specific server configuration (if applicable).

# Running the app
## To obtain a new authorization token
```
source env.local
pipenv run python test.py auth
```

## To reuse an existing token
```
source env.local
pipenv run python test.py
```

a.k.a. [Usu](https://github.com/usu)'s opinionated development stack

This guide brings you from 0 to a locally running instance of ecamp3 on Windows. The setup is highly opinionated. Many other development stacks are possible, but this is the one that works best for me.

At the end of this guide you will
* have a running instance of the complete ecamp3 application (running in Docker via WSL)
* have a IDE setup
* know how to start coding and contributing to the project
* know hot to test & debug your code

This guide will not go into the details of the application architecture. Check the Wiki for more information on how the code is organized and individual services are interlinked.

# Setting up Docker environment

## Install Docker and WSL2

1. **Set up WSL2** as described here: https://docs.microsoft.com/en-us/windows/wsl/install-win10  
For this guide I chose Ubuntu as the WSL distro. Feel free to chose any distro that is suitable for you, however code examples below might change slightly in that case.

2. **Install Docker** for Windows:
https://docs.docker.com/docker-for-windows/install/

3. **Enable WSL2 support** in Docker:
https://docs.docker.com/docker-for-windows/wsl/

Optionally:

4. Install Windows Terminal: https://aka.ms/terminal

**Why Docker?** Docker allows to encapsulate the complete application in separate containers. This ensures every developer runs on the same environment. The time needed to setup the application is minimal. No need to install and setup `php`, `apache`, `mysql`, `node` etc. as everything comes preconfigured in the Docker containers.

**Why WSL2?** Running Docker natively under Windows without WSL brings a huge performance impact for mount points. You really don't want to run the provided setup without WSL2.

## Download source code

1. Open Windows terminal and **start a new Ubuntu terminal** or start Ubuntu directly from Windows start menu
  You'll be asked to create a user and password on first startup.

2. IMPORTANT CAVEAT: If you start Ubuntu from Windows terminal, the current working directory on Windows will automatically be mounted and set as current directory. Avoid to work from the Windows mount point.
Switch to home folder on Linux filesystem, e.g.
```console
usu@MY-MACHINE:/mnt/c/Users/urban$ cd /home/usu
usu@MY-MACHINE:~$ 
```
_**Why?** By default, the Ubuntu terminal starts with the Windows filesystem mounted under `/mnt/c` as the current directory. You want to avoid your code being placed there. Otherwise you'll encounter the same performance hit that you wanted to avoid by using WSL2 in the first place._

3. Download eCamp source code  
```console
$ git clone https://github.com/ecamp/ecamp3.git
$ cd ecamp3
```
In case git is not preinstalled, run `sudo apt-get update && sudo apt-get install git`

## Run docker for the first time
The simplest way to jump-start all container is by running docker compose:
```bash
docker-compose up
```
Docker compose will build & start all necessary containers, download & install dependencies and setup & seed the database. This routine can take a while when you start it for the first time. Grab a coffee ☕ and wait for the terminal to calm down!

### Alternative with make
For some more fine control over docker-compose during development, you can alternatively trigger the setup process and fire-up ecamp3 via make command.
Run `sudo apt-get update && sudo apt-get install make` and then use
* `make setup` to run the first-time setup process
* `make install` to install necessary dependencies during development
* `make run` to only run containers without any setup/install routines (+ only frontend output is echoed to the terminal for a cleaner output)

### Check all containers are running healthy
Open Docker Desktop Dashboard from Windows tray icon. You should find an overview of all running containers, check their health status, see logging output or CLI into the container for troubleshooting.

### Run application
Open your preferred browser and navigate to http://localhost:3000. The ecamp3 frontend is loading. Login with
* user: `test-user`
* password: `test`

Open another browser tab and navigate to http://localhost:3001/api. You'll see the root point of the backend API.

Congratulation 🎊 eCamp3 is running and you can start exploring & coding.

# Setting up IDE
You can use any editor to change the source-code. However, for serious development you probably want to use an IDE at some point. We can strongly recommend VS Code as it
* is free & simple to use
* has tons of good extensions
* works seamlessly with WSL

## Install VS Code
1. Download and install VS Code from https://code.visualstudio.com/download

2. Run VS Code directly from Ubuntu:
```
$ code .
```
This will fire up VS Code on Windows but remotely connected to your code directory on Ubuntu. Check the green WSL status box in the bottom-left corner. For mote details see https://code.visualstudio.com/docs/remote/wsl.

3. At first start you'll prompted to install VS Code server on WSL. Click "install".

## Install recommended extensions
VS Code has a vast number of extensions that support your development experience. Feel free to use any that are convenient to you. I recommend to install the following extensions as a bare minimum.

Syntax highlighting and intellisense for PHP and VueJS
* VueJS tooling: [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
* PHP code completion: [PHP IntelliSense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)   
  PHP is needed as executable on Ubuntu; run `sudo apt-get update && sudo apt-get install php`)
  Also, as recommended by the extension it's recommend to disable the VS Code built-in PHP suggestions in Settings under `Extensions`->`PHP`->`Suggest: Basic`

Optional extensions that could support development process:
* Docker: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
* Github Pull Requests and Issues: https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github

## Code auto formatting
Our source has includes rules for code formatting. You probably don't want to learn these rules by heart & automate proper code formatting (e.g. linting). Linters for PHP (php cs fixer) and Javascript (eslint) can be run from console. The script are also included in the test suite. Your pull request tests will fail if source code is not properly formatted/linted.

However, it's much more convenient to let the IDE do the work automatically. You can install relevant extensions and enable automatic linting whenever you save.

### PHP Linting
* Install PHP CS Fixer runtime as describes on https://github.com/FriendsOfPHP/PHP-CS-Fixer
e.g. with curl
```
$ curl -L https://cs.symfony.com/download/php-cs-fixer-v2.phar -o php-cs-fixer
$ sudo chmod a+x php-cs-fixer
$ sudo mv php-cs-fixer /usr/local/bin/php-cs-fixer
```
* Install [PHP CS Fixer extension](https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer)

### Javascript linting
* Install [ESLint extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* Disable built-in Javascript formatter in Settings under `Extensions`->`TypeScript`->`Format: Enable`
* Enable ESLint extension as formatter `Extensions`->`ESLint`->`Format: Enable`

In order for eslint to work, you need to open to frontend folder as the current workspace. Otherwise necessary eslint packages are not found and loaded properly.
```
$ cd frontend
$ code .
```

The extension needs ESLint to be available on Ubuntu. Normally, VS Code should automatically detect this dependency already installed in `frontend/node_modules/eslint`. Press "Allow Everywhere" to confirm"

### Format on save
* Enable `Format on Save` in VS Code under `Settings` -> `Text Editor` -> `Formatting`

### Complete settings.json
By now, your VS Code User settings (settings.json) should contain the following:
```
{
    "editor.formatOnSave": true,
    "php.suggest.basic": false,
    "php.validate.enable": false,
    "javascript.format.enable": false,
    "eslint.format.enable": true
}
```

# Contribute 
Coming soon...
https://github.com/ecamp/ecamp3/blob/devel/CONTRIBUTING.md

# Test & debug your code
Coming soon...

## Debugging Backend / PHP

## Postman Setup

## Debugging Frontend



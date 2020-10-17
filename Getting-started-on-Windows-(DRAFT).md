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

**Why Docker?** 

**Why WSL2?** Running Docker natively under Windows without WSL brings a huge performance impact for mount points. You really don't want to run the provided setup without WSL.

## Download source code

1. Open Windows terminal and **start a new Ubuntu terminal** or start Ubuntu directly from Windows start menu
  You'll be asked to create a user and password on first startup.

2. IMPORTANT CAVEAT: If you start Ubuntu from Windows terminal, the current working directory on Windows will automatically be mounted and set as current directory. Avoid to work from the Windows mount point.
Switch to home folder on Linux filesystem, e.g.
```bash
usu@MY-MACHINE:/mnt/c/Users/urban$ cd /home/usu
usu@MY-MACHINE:~$ 
```
_**Why?** By default, the Ubuntu terminal starts with the Windows filesystem mounted under `/mnt/c` as the current directory. You want to avoid your code being placed there. Otherwise you'll encounter the same performance hit that you wanted to avoid by using WSL2 in the first place._

3. Download eCamp code  
```bash
git clone https://github.com/ecamp/ecamp3.git
cd ecamp3
```
In case git is not preinstalled, run `sudo apt-get update && sudo apt-get install git`

## Run docker for the first time
The simplest way to jump-start all container is by running docker compose:
```bash
docker-compose up
```
Docker compose will start all necessary containers incl. download and installation of dependencies and setup/seeding of the database. This routine can take a while when you start it for the first time. Grab a coffee ☕ and wait for the terminal to calm down!

### Alternative with make
For some more fine control over docker-compose during development, you can alternatively trigger the setup process and fire-up ecamp3 via make command.
Run `sudo apt-get update && sudo apt-get install make` and then use
* `make setup` to run first-time setup process
* `make install` to install necessary dependencies
* `make run` to only run containers without any setup/install routines (+ only frontend output is echoed to the terminal for a cleaner output)

### Check all containers are running healthy


```
sudo apt-get update && sudo apt-get install make
make setup
```



# Setting up IDE (VS Code)

https://code.visualstudio.com/download

Run VS Code directly from WSL:

`$ code .`

## Install recommended extensions

## Code auto formatting


# Contribute 
https://github.com/ecamp/ecamp3/blob/devel/CONTRIBUTING.md

# Test & debug your code

## Debugging Backend / PHP

## Postman Setup

## Debugging Frontend



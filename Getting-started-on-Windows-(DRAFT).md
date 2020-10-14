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

1. Set up WSL2 as described here: https://docs.microsoft.com/en-us/windows/wsl/install-win10  
For this guide I chose Ubuntu as the WSL distro. Feel free to chose any distro that is suitable for you, however code examples below might change slightly in that case.

2. Install Docker for Windows:
https://docs.docker.com/docker-for-windows/install/

3. Enable WSL2 support in Docker:
https://docs.docker.com/docker-for-windows/wsl/

Optionally:

4. Install Windows Terminal: https://aka.ms/terminal

**Why Docker?** 

**Why WSL2?** Running Docker natively under Windows without WSL brings a huge performance impact for mount points. You really don't want to run the provided setup without WSL.

## Download code

1. Open Windows terminal and start a new Ubuntu terminal

2. IMPORTANT: Switch to any folder on Linux filesystem, e.g.
```bash
cd /home/usu
```
_**Why?** By default, the Ubuntu terminal starts with the Windows filesystem mounted under `/mnt/c` as the current directory. You want to avoid your code being placed there. Otherwise you'll encounter the same performance hit that you wanted to avoid by using WSL2 in the first place._

3. Download eCamp code  
```bash
git clone https://github.com/ecamp/ecamp3.git
cd ecamp3
```

## Run docker for the first time
```bash
docker-compose up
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



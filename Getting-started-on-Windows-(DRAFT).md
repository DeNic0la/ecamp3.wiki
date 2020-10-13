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
1. Install Docker for Windows:
https://docs.docker.com/docker-for-windows/install/

2. Set up WSL2 and enable WSL support in Docker as described here:
https://docs.docker.com/docker-for-windows/wsl/

For this guide I chose Debian as the WSL distro. Feel free to chose any distro that is suitable for you, however code examples below might change slightly in that case.

Why running Docker on WSL2: Running Docker natively under Windows without WSL brings a huge performance impact for mount points. You really don't want to run the provided setup without WSL.

## Download code

## Run docker for the first time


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



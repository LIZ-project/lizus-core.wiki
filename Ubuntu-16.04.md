# LIZ Cold Masternode Setup  

This guide provides instructions for deploying and starting a masternode on the LIZ network. 

This guide is a temporary guide and will be updated as soon as the new wallet is released.

## Basic Requirements

    10.001 LIZ
    A main wallet (We’ll use the Windows Wallet)
    A Server (Ubuntu 16.04 that will be online 24/7)
    (OPTIONAL) WinSCP (https://winscp.net/eng/download.php)


## Getting the Ubuntu Server ready

### Updating

   Once you’ve logged in for the first time on your new Ubuntu Server you should always update your package lists from the repositories.

`apt-get update`

## Installing needed libraries

The LIZ Daemon needs some basic libraries in order to run.
Let’s get them:

`apt-get install git automake build-essential libtool autotools-dev autoconf pkg-config libssl-dev libboost-all-dev software-properties-common libevent-dev`

`add-apt-repository ppa:bitcoin/bitcoin`

`apt-get update && apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev`


## Compiling the Daemon

Now it’s time to compile the daemon on your own. You'll need to create a SWAP file if your server is running with less than 1Gb of RAM. 

## Getting the newest version

`https://github.com/LIZ-project/lizus-core/`
OR updating an existing LIZ

`cd LIZ && git pull`

### Compiling the source

`cd lizus`

`cd lizus-core/src`

`chmod 755 leveldb/*`

`make -f makefile.unix`


## Running the Daemon the first time

Running the Daemon the first time will help us to create the basic folder structure and to check for errors.

IMPORTANT: The path is different for the ones who compiled on there own and the ones who downloaded the precompiled files!

/root/lizus/src/lizud -daemon
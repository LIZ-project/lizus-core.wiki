# LIZ Cold Masternode Setup  

This guide provides instructions for deploying and starting a masternode on the LIZ network. 

This guide is a temporary guide and will be updated as soon as the new wallet is released.

## Basic Requirements

    10.001 LIZ
    A main wallet (We’ll use the Windows Wallet)
    A Server (Ubuntu 16.04 that will be online 24/7)
    (OPTIONAL) WinSCP (https://winscp.net/eng/download.php)


# Getting the Ubuntu Server ready

### Updating

   Once you’ve logged in for the first time on your new Ubuntu Server you should always update your package lists from the repositories.

`apt-get update`

## Installing needed libraries

The LIZ Daemon needs some basic libraries in order to run.
Let’s get them:

`apt-get install git automake build-essential libtool autotools-dev autoconf pkg-config libssl-dev libboost-all-dev software-properties-common libevent-dev`

`add-apt-repository ppa:bitcoin/bitcoin`

`apt-get update && apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev`


# Compiling the Daemon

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


# Running the Daemon the first time

Running the Daemon the first time will help us to create the basic folder structure and to check for errors.

`/root/lizus/src/lizud -daemon`


## Editing the configs

Once you’ve run the Daemon for the first time - it will show you to setup a rpcuser and rpcpassword and close right after it - it has also created the folder structure where the blockchain and all config files are going to be.
We want to edit those files now slightly but we’ll come back later for the finishing touch.

The easiest way is to use WinSCP to edit your conf-files. If you are somehow don’t want to use WinSCP follow these steps:

`apt-get install nano`

Nano is a great console-based text-editor.

`nano /root/.lizus/lizus.conf`

Let’s open the lizus.conf located in the .lizus folder. This folder was created by the daemon on the first run!


What goes inside the config?

Your configuration files gets read by the ALQO-Daemon on startup.
There are a lot of things you can tweak, add or remove.

This is just a basic configuration for a simple masternode setup:

`###############################################`
`##                        MY MASTERNODE_01`
`###############################################`
`rpcuser={CHOOSE A RANDOM USER}`
`rpcpassword={CHOOSE A RANDOM PASSWORD}`
`rpcallowip=127.0.0.1`
`listen=1`
`server=1`
`daemon=1`
`logtimestamps=1`
`maxconnections=256`
`masternode=1`
`externalip={YOUR SERVER IP}`
`bind={YOUR SERVER IP}`
`masternodeaddr={YOUR SERVER IP}`
`masternodeprivkey={YOURPRIVKEY - WE WILL GET THAT LATER}`
`addnode=85.25.138.64`
`addnode=85.25.251.198`
`addnode=85.25.251.199`
`addnode=80.209.227.9`
`addnode=80.209.228.190`
`addnode=80.209.228.191`
`addnode=80.209.228.192`
`addnode=80.209.228.193`
`addnode=80.209.228.189`
`addnode=80.209.228.194`
`addnode=8.209.228.197`
`addnode=80.209.228.196`
`addnode=80.209.228.195`

Save the config and let’s get over to the main-wallet.

Tested on Ubuntu 16.04 

`sudo apt-get update`

`sudo apt-get install git build-essential libboost1.58-all-dev libssl-dev libdb5.3++-dev libminiupnpc-dev `

`git clone https://github.com/1MillionCoin/1MillionCoin`

`cd 1MillionCoin/src/`

`make -f makefile.unix`

now run it with `./1millioncoind`

to edit the config run `nano ~/.1MC/1MillionCoin.conf`
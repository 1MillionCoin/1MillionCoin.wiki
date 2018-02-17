For security reasons, please made a backup of your wallet.dat before start


# QT Wallet with GUI

* Synchronized your local wallet.
* Go to _MasterNodes_  section and select _My MasterNodes_ tab
* Click on _Create..._ button
* In the Alias field, write any name your MasterNode.
* In the Address field, your external IP address : port P2P (default 11110) click OK.
* Open the port on your router/firewall
* Click _Copy address_ button and Send to the address 10000 1MC exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named 1MillionCoin.conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\1MC`
  * Mac: `~/Library/Application Support/1MC`
  * Linux: `~/.1MC`
* Replace the rpcuser, rpcpass and port field. 
* Restart the wallet, unlock it and press button _Start_ your MasterNode


# Linux daemon

* [Install it](https://github.com/1MillionCoin/1MillionCoin/wiki/Linux-daemon-install) , sync and follow this commands
* `./1millioncoind masternode genkey` (Copy the response)
* `./1millioncoind getaccountaddress MN` (To create a new address for the MasterNode)
* Transfer 10000 1MC to the address created on previous step and, and wait for 20 confirmations
* `./1millioncoind masternode outputs`
* Stop the wallet with `./1millioncoind stop`
* Edit the config with `nano ~/.1MC/1MillionCoin.conf` and add your parameters [like this example](https://github.com/1MillionCoin/1MillionCoin/blob/master/examples/1MillionCoin.conf)
* Open the port on your router/firewall
* Start the wallet with `./1millioncoind`
* Start the masternode with `./1millioncoind masternode start`
* Check if you are on the masternode list `./1millioncoind masternode list pubkey`


# Cold/Hot Wallet Setup
## QT Wallet Setup
* Synchronized your local wallet.
* Go to _MasterNodes_  section and select _MasterNodes_  tab
* Click on _Create..._ button
* In the Alias field, write any name your MasterNode.
* In the Address field, VPS IP address : port P2P (default 11110) click OK.
* Click _Copy address_ button and Send to the address 10000 1MC exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named 1MillionCoin.conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\1MC`
  * Mac: `~/Library/Application Support/1MC`
  * Linux: `~/.1MC`
* Replace the rpcuser, rpcpass and port field.
* Open the port on your router/firewall
* Restart the wallet
* Unlock your wallet
* Press button _Start_ to start your 1MC MasterNode

## VPS Setup 
* Get a VPS from a provider like [DigitalOcean](https://m.do.co/c/27844ae8c478), [Vultur](https://www.vultr.com/?ref=7311163), [Amazon AWS](https://aws.amazon.com/es/), etc. 
   - Recommended VPS size at least 1gb RAM 
   - **It must be Ubuntu 16.04 (Xenial)**
* Log into your VPS and [install the 1MC daemon following this guide](https://github.com/1MillionCoin/1MillionCoin/wiki/Linux-daemon-install)
* Wait for Synchronize it
* Stop the wallet with `./1millioncoind stop`
* Edit the config with `nano ~/.1MC/1MillionCoin.conf` and the same config than your local wallet 
* Open the port on your router/firewall
* Start the wallet with `./1millioncoind`
* Start the Masternode with `./1millioncoind masternode start` you will get _masternode started remotely_ response

* Check if you are on the QT Wallet Masternode list

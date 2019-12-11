Welcome to the tails-cold-storage wiki!

# Introduction
In this guide we will create a cold storage Bitcoin wallet using Tails.

# Requirements

* 1 Computer
* 1 USB sticks
* 1 Extra backup device (USB, SD-card, ...)
* Dice (6-sided) for generating entropy

Ideally, the computer has the Wifi-adapter and hard-drive physically removed. Make sure you trust the hardware you are using to generate your wallet. If you don't know how to remove the Wifi-adapter, search around on YouTube for video's on how to replace it for your specific computer model. 

# Installing Tails OS
## Description
> Tails is a live operating system that you can start on almost any computer from a USB stick or a DVD.
>
> It aims at preserving your privacy and anonymity, and helps you to:
> * use the Internet anonymously and circumvent censorship;
> * all connections to the Internet are forced to go through the Tor network;
> * leave no trace on the computer you are using unless you ask it explicitly;
> * use state-of-the-art cryptographic tools to encrypt your files, emails and instant messaging.

[Source](https://tails.boum.org/index.en.html)

## Installation
To install Tails OS, follow the steps on [this page](https://tails.boum.org/install/index.en.html).

## Configuration
After installation, you can _optionally_ create a Persistent storage volume on the USB.

> If you start Tails from a USB stick, you can create a persistent volume in the free space left on the USB stick. The files in the persistent volume are saved encrypted and remain available across separate working sessions.
>
> You can use this persistent volume to store any of the following:
> * Personal files
> * Some settings
> * Additional software
> * Encryption keys
> 
> The persistent volume is an encrypted partition protected by a passphrase.
> 
> Once the persistent volume is created, you can choose to activate it or not each time you start Tails. 

[Source](https://tails.boum.org/doc/first_steps/persistence/index.en.html)

Note that creating a persistent volume is not necessary for this guide. If you decide not to use the persistent volume, your wallet will be more akin to a 'paper wallet' and the seed backup is your primary recovery mechanism. If you decide to use the persistent storage, your Tails OS USB will contain a copy of the seed (and can thus be used for offline signing).

The choice is a personal one. If you want to be able to spend from the wallet occasionally, I suggest that you use the persistent volume with a strong passphrase. To get an idea of what a strong passphrase is, you can check out [this page](https://coldbit.com/can-bip-39-passphrase-be-cracked/). For the purpose of this guide, we will use the ['EFF Diceware Short Wordlist'](https://www.eff.org/files/2016/09/08/eff_short_wordlist_1.txt).

## Generating entropy
Ideally, you want to be using casino-grade dice for generating entropy. Roll 4 dice on a fair surface and read the word from the printed wordlist. Write the word down carefully and continue until you have sufficient entropy. Six words from the short wordlist corresponds to 1296^6 combinations or 62 bits of entropy.

# Creating a wallet
## Air-gapped cold storage wallet
You should now have a trusted computer (ideally without wifi connection) that is running a trusted Tails OS. If you plan to use the persistence volume, you may start Tails and unlock the volume in the startup dialog. Do not enable networking (although this is pointless if the wifi-card has been removed).

Tails OS (version 4.1) has Electrum wallet installed by default.

Create a new wallet and follow the wizard in Electrum. You will be given 12 words for your wallet generation seed.

[optional] You may choose to extend your seed with a BIP39 passphrase.

## Backup Seed
We will use 2 backup methods. You may choose to use both or use only one.

Backup #1
* Open a text editor
* Copy the 12 words into the editor
* Confirm the 12 words in the Electrum Install Wizard.
* You can encrypt your wallet keys (locally on the persistent volume) using an extra password (optional).
* Your seed should still be in the clipboard. Select 'Encrypt Clipboard with Passphrase'
* Enter a passphrase. This need not be the same passphrase as your persistent volume.
* Confirm the passphrase
* Select the seed in the text editor and paste your clipboard. Your file should now contain a passphrase-encrypted pgp message.
* Save the file into your extra backup device (USB #2, SD-card, ...)

Backup #2
* Write down the 12 words on paper. You can also stamp or engrave your seed phrase in metal for durability.

Note:
You may want to save the master key of your wallet onto the extra backup device. This needn't be encrypted but this information is sensitive in the sense of your personal privacy. Anyone with this master key can track the balances of your wallet.

## Watch-only wallet

If you saved the master key of your wallet, you may create a watch-only wallet on a second computer.
* Open Electrum
* Create New Wallet (Ctrl+N)
* Give your wallet a good name
* Select option 1: 'Standard wallet'
* Select option 3: 'Use a master key'
* Copy the master key from your extra backup device into the dialog box. Press 'Next'
* Optionally, encrypt the local wallet file with a password

IMPORTANT: Run your own node and connect Electrum to this node (preferably over Tor)

# Test your wallet

# Store your backups
This page explains how to set up, build, and run the SearchSECO-miner client from scratch, including wallet setup, configuration, dependencies, building, and execution.

## 🔐 1. Create a MetaMask Wallet and Connect to the DAO

Before running the miner, create a MetaMask wallet account and connect it with the DAO.

Follow the official reference here:
➡️ https://docs.secureseco.org/searchseco-integration/mining


## 🛠 2. Build SearchSECO-miner from Scratch

Clone the repository

`git clone https://github.com/SecureSECODAO/searchSECO-miner.git`

`cd searchSECO-miner/src/config`


## ⚙️ 3. Configure the Miner


Navigate to the config directory:

`cd searchSECO-miner/src/config`


Edit the following files.


### 3.1 Update .env

Example (replace with your values):

`MINER_NAME=<your_miner_name>`

`GITHUB_TOKEN=<your_personal_github_token>`

`PERSONAL_WALLET_ADDRESS=<your_wallet_address>`


### 3.2 Update config.ts


Set database host and port:

DB_PORT: 8003,
DB_HOST: '131.211.31.209',


## 📦 4. Initialize Submodules

The following command will pull and update all the submodules of SearchSECO

git submodule init && git submodule update --init --recursive


## 🧱 5. Build the Native C++ Crawler

cd ./src/modules/searchSECO-crawler/cpp

make    # install g++ if missing

cp seseco_pid1 ~/bin

export PATH="$PATH:$HOME/bin"

source ~/.bashrc

### Optional check:

cat ~/.profile
export PATH=$PATH:$HOME/bin


Run the crawler to verify installation:

seseco_pid1 /a/b

## 🟩 6. Install Node.js (if not installed)

Install NVM

sudo apt update
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
source ~/.bashrc

Install Node + use version 18

nvm -v
nvm install node
nvm install 18
nvm use 18


## 📦 7. Install npm dependencies and build

npm i
npm run build-unix
npm run start-unix  (optional)


## 📚 8. Installing srcML

Install required dependency:
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.0g-2ubuntu4_amd64.deb
sudo dpkg -i libssl1.1_1.1.0g-2ubuntu4_amd64.deb

Install srcML

Download the correct package from:

➡️ https://www.srcml.org/

Example installation (Ubuntu 20.04):

sudo dpkg -i srcml_1.0.0-1_ubuntu20.04.deb


Verify installation:

srcml

## 🚀 9. Running SearchSECO-miner

Run using a standalone executable (latest release)

Download the latest release from the SearchSECO-miner GitHub page.

Run the miner:

miner <command> [options]


Required options (example):

--github_token, -g [YOUR_GITHUB_TOKEN]

## ⚡ 10. Executing the Application

Ensure all installation steps above are complete

Use a fine-grained GitHub token

Example (replace with your own):

github_pat_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

Build again before execution

npm run build-unix

Run mining tasks

Check a repository:

npm run execute -- check https://github.com/google/transitfeed -V 5


Start mining:

npm run execute -- start -V 5

Get command help:

npm help run-script


Your SearchSECO-miner environment is now fully set up and ready.

🎉 Voilà!

🔗 Reference

➡️ https://docs.secureseco.org/searchseco-integration/mining

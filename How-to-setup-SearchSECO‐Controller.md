This page explains how to run, build, configure, and update the SearchSECOController component, either using Docker directly or by building the controller from source.

## 🚀 1. Run SearchSECOController (No Build Needed)

If you want to run the controller immediately without building:

docker run --name controller-container \
  -e "github_token=<github_token>" \
  -e "worker_name=<worker_name>" \
  searchseco/controller:master


Replace:

<github_token> → your GitHub fine-grained token

<worker_name> → your chosen worker/client identifier

## 🛠 2. Build SearchSECOController From Scratch


git clone https://github.com/SecureSECO/SearchSECOController

cd SearchSECOController

git checkout development

## ⚙️ 3. Configure the Controller

### 3.1 Update config.txt

Edit:

SearchSECOController/cfg/config.txt


Add your GitHub username and token:

github_username : <your_username>
github_token : <your_github_token>


Add a custom name for your controller client.

### 3.2 Add environment variables

Create a .env file inside the project root:

API_IPS=131.211.31.209?8003

### 3.3 Apple M1/M2 Users (Required)

If you're on Apple Silicon:

softwareupdate --install-rosetta

## 🔗 4. Initialize Submodules

git submodule init
git submodule update

## 🛠 5. Build the Docker Image

Standard build:

docker build -t controller-image .


Apple M1/M2 build (required):

docker build -t controller-image . --platform linux/amd64


Note:
If you encounter “permission denied,” try:

sudo docker build -t controller-image .


## 🚢 6. Run the Docker Container

Run interactively:

docker run --name=controller-container --network=host -i controller-image


Run in the background with automatic restart:

docker run --name=controller-container \
  --network=host \
  -d --restart=always \
  controller-image


## 🔄 7. Updating the Controller

To pull the latest version:

git pull origin
git submodule update
docker build -t controller-image . --platform linux/amd64


##🧪 8. Running SearchSECOController Manually

Copy the command and update the github_token:

docker run \
  --name controller-image \
  --entrypoint="./controller/build/searchseco" \
  -e "github_token=<your_github_token>" \
  -e "worker_name=<your_worker_name>" \
  controller-image \
  check https://github.com/<user>/<repo>


Example (replace values for your setup):

docker run \
  --name controller-image \
  --entrypoint="./controller/build/searchseco" \
  -e "github_token=github_pat_xxxxxxxxxxxxxxxxxxxxx" \
  -e "worker_name=aminul" \
  controller-image \
  check https://github.com/aminuldidar/Clustering-GRETA

😜 Have fun!
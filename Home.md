# Welcome to the MedICI wiki!

This is based on [CodaLab](https://github.com/codalab/codalab-competitions) heavily so make sure to check out their [wiki](https://github.com/codalab/codalab-competitions/wiki) which has a ton of useful info on how to use that part of the platform. This wiki will serve as the go to resource for setting this up from an Azure perspective and integrating certain hacks like docker submissions. 

## Getting Started

### VM deploy
First go to Azure and deploy a VM. I use ubuntu 18 LTS and from there a 8GB environment but a 4GB will do. I may add on other software as time goes on and want to make sure there is room for those pieces.

Be sure to configure the DNS:
Under the VM settings in Azure there should be a "DNS name" under the "Overview" blade on the left. If you edit that you can set the DNS name and we will need that later on.


### Storage Deploy
We need a storage account to work with and for the app to write data to.

Checklist for storage:  
* CORS settings:  
    - Allowed Origins: *
    - Allowed Methods: (I select all) "DELETE|GET|HEAD|MERGE|POST|OPTIONS|PUT|PATCH"
    - Allowed Headers: *
    - Exposed Headers: *
    - Max Age: 200

* Containers (create them):
    - public: With access setting "Blob"
    - bundles: With access setting "Private"

### Network Settings (ports to open):
* SSH: port 22 if not already open
* HTTP (80) and HTTPS (443) for the website to be publicly available
* CodaLab Ports: 5672,15672,5671,15671,5555 for rabbitmq and flower

### install docker and docker-compose
Use the official [docs](https://docs.docker.com/engine/install/ubuntu/) to be up to date, but as of March 23, 2021 this works:
```
# [1] install docker
# Update the apt package index and install packages to allow apt to use a repository over HTTPS:
echo "[1] Install docker";
sudo apt-get remove docker docker-engine docker.io containerd runc -y;
sudo apt-get update -y;
sudo apt-get install \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg-agent \
  software-properties-common -y;

# Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Use the following command to set up the stable repository
sudo add-apt-repository \
 "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
 $(lsb_release -cs) \
 stable"

# Install Docker Engine
sudo apt-get update -y;
sudo apt-get install docker-ce docker-ce-cli containerd.io -y;

# Verify that Docker Engine is installed correctly by running the hello-world image.
sudo docker run hello-world

# Add user to docker group
sudo usermod -aG docker $USER


# [2] Install Docker Compose
echo "[2] Install Docker Compose";
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Now change the permissions in /usr/local/bin/docker-compose to use docker-compose:
sudo chmod +x /usr/local/bin/docker-compose
echo "try docker-compose in the terminal to check if installed"
echo "While you've been added to docker group, you need to sign out and back in for changes to take effect."

```

### Git Clone Code:
Once you ssh into the vm you can clone the repo right in your home directory, but I like to put it in a folder called 'src'. This is because I may put other apps on this VM and want them all here. It shouldn't really matter.
```
mkdir src; cd src;
git clone clone https://github.com/QTIM-Lab/MedICI.git
```

I set this up so that our project (the one you clone from) is repo that has git [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). So in order to access the code we have to pull the sbmodules post ```git clone```.

```
git submodule init
git submodule update
```

### ENVIRONMENT variables
Now we need to copy the .env_sample file to .env and add our data:
```
cp .env_sample .env
```

Change these sections:  
* "# Uncomment to use AWS" and comment everything out.
* "# Uncomment to use Azure" uncomment this section and make sure it looks as follows:

```
# Uncomment to use Azure
DEFAULT_FILE_STORAGE=codalab.azure_storage.AzureStorage
AZURE_ACCOUNT_NAME=
AZURE_ACCOUNT_KEY=
AZURE_CONTAINER=public
# Only set these if bundle storage key is different from normal account keys
# BUNDLE_AZURE_ACCOUNT_NAME=
# BUNDLE_AZURE_ACCOUNT_KEY=
BUNDLE_AZURE_CONTAINER=bundles
```
> Edit AZURE_ACCOUNT_NAME and AZURE_ACCOUNT_KEY from your storage account settings under the "Access Keys" blade.

Edit CODALAB_SITE_DOMAIN=<DNS you made earlier>.
> "localhost" is fine for local development.

Now it's not in the file by default but in order for email to work you have to add some environment variables. Add this section to the bottom of .env:

```
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.sendgrid.net'
EMAIL_HOST_USER = '<insert username>'
EMAIL_HOST_PASSWORD = '<insert password>'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = 'info@codalab.org'
SERVER_EMAIL = 'info@codalab.org'
```

We use sendgrid and it works great!

> Note as of Q4 2020 I believe sendgrid only allows auth via the [apikey](https://sendgrid.com/docs/for-developers/sending-email/upgrade-your-authentication-method-to-api-keys/).

### Launch
```
cd ~/src/MedICI/codalab;
docker-compose up -d
```

> This will take approx. 15 min give or take.

## Add Private Azure Repo for Docker Submissions (Optional)

### Install [az cli](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt)
```
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

the login:
```
az login
```

### Azure Container Registry (Optional for private registries)
Add Azure Credentials and Names for ACR and Service Principal:
file .env:
```
# More Azure Credentials
#AZURE_TENANT_ID=
#AZURE_CLIENT_ID=
#AZURE_CLIENT_SECRET=
#AZURE_SUBSCRIPTION_ID=
#CONTAINER_REGISTRY_RESOURCE_GROUP=
#AZURE_CONTAINER_REGISTRY=
```
Use codalab/helpers/create_acr_repo.sh to create a container registry in azure under your resource group:
```
cd codalab/helpers/;
./create_acr_repo.sh;
```
Once the registry is created we need to make a temp directory in /tmp/codalab/docker_images. As users upload the necessary files for their docker submission, those files will be copied here and used to build the docker image on site.
```
mkdir /tmp/codalab/docker_images
```
> May require sudo rights.

## Template Competition
Go to this [template challenge](https://github.com/QTIM-Lab/MedICI-Challenge-Bundles/tree/main/Template) and use create_comp_bundle.sh to create necessary *.zip files needed to make "Template_Competition_Bundle_2020.zip". Once created, upload it via the "My Competitions" link at the top of the page and then go to "competitions I'm Running" and select "Create Competition". Finally upload the *.zip by clicking "Upload definition...".

### Data Submission

### Docker Submissions

Will need (maybe not actually...):
[Nvidia-docker](https://github.com/codalab/competitions-v1-compute-worker/tree/162-nvidia-worker)

If you want to run using .env configuration:
Edit .env_sample and save it as .env in nvidia-worker adjacent to codalab under MedICI.

Make sure the temp directory you select is created and pass it in this command

nvidia-docker run \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v /var/lib/nvidia-docker/nvidia-docker.sock:/var/lib/nvidia-docker/nvidia-docker.sock \
    -v /tmp/codalab:/tmp/codalab \
    -d \
    --name compute_worker \
    --env-file .env \
    --restart unless-stopped \
    --log-opt max-size=50m \
    --log-opt max-file=3 \
    codalab/competitions-v1-nvidia-worker:latest

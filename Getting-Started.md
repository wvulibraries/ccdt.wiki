This page lists installation instructions for both local and server installation.

## 1. Local Install
Want to give **Constituent Correspondence Data Tool** a quick run? or want to develop and test new features? Try installing locally using `docker`.

### 1.1 Install requirements
Following are the required tools to get started with the local installation:

1. **[docker](https://www.docker.com/)**
2. **[git](https://git-scm.com/downloads)**

### 1.2 Clone the repo 

Clone the repo using the following command:

```bash
# This command will clone the Constituent Correspondence Data Tool
git clone https://github.com/wvulibraries/rockefeller-css.git
```

### 1.3 Start docker environment

The [`docker-compose.yml`](https://github.com/wvulibraries/rockefeller-css/blob/master/docker-compose.yml) describes each container that is needed for the application. Compose will download or build each individual container that is used in the project. Run the following to start:

```shell
# Change directory to project root
cd rockefeller-css

# Start docker provisioning
docker-compose up
```

### 1.4 Setup the project

Once the provisioning is finished, the environment will have all the necessary containers running. Run the following command it should show you 4 containers  (rockefellercss_web, rockefellercss_app, mysql, tika). 
```shell
docker ps

Next change to the scripts directory
# change directory into scripts directory
cd /rockefeller-css/scripts/

# run the automated script to complete the setup
./setup-docker.sh 

# start the job queue 
./start-job-queue.sh
 
```
## 2. Server Install
### 2.x Request Entity Too Large
You may get a error message "Request Entity Too Large" if your flat file is larger than the default size of 8 Meg. To increase this open the /etc/php.ini and change the post_max_size = 8M set it to an amount larger than the file you are trying to import.

## 3. Creating Collections and Importing Flat files
### 3.x Flat File Storage
Once uploaded the flat files are stored in the following location /rockefeller-css/src/project-css/storage/app/flatfiles/
under vagrant this folder gets mapped to /var/www/html/project-css/storage/app/flatfiles/
### 3.x Database File Storage
Files associated to a table need to be manually uploaded to /vagrant/src/project-css/storage/app/{tablename}. If there are subfolders they can be included in the folder as well along with the files.

## 4.x Development Notes
### 4.x Running PHPUnit
run a interactive terminal in the rockefellercss_php docker container and then run phpunit. Example below

```shell
docker exec -it rockefellercss_php /bin/bash
vendor/bin/phpunit
```
 
If you want to have a html report of the coverage test run the follwoing instead.
```shell 
vendor/bin/phpunit --coverage-html=coverage
```

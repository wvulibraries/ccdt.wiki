This page lists installation instructions for both local and server installation.

## 1. Local Install
Want to give **Constituent Correspondence Data Tool** a quick run? or want to develop and test new features? Try installing locally using `vagrant`.

### 1.1 Install requirements
Following are the required tools to get started with the local installation:

1. **[vagrant](https://www.vagrantup.com/docs/installation/)**
2. **[git](https://git-scm.com/downloads)**

### 1.2 Clone the repo 

Clone the repo using the following command:

```bash
# This command will clone the Constituent Correspondence Data Tool
git clone https://github.com/wvulibraries/rockefeller-css.git
```

### 1.3 Start vagrant environment

The [`Vagrantfile`](https://github.com/wvulibraries/rockefeller-css/blob/master/Vagrantfile) downloads and provisions a development environment on top of `Centos 7.2` vagrant box. Run the following command to trigger the vagrant environment:

```shell
# Change directory to project root
cd rockefeller-css

# Start vagrant provisioning
vagrant up
```

### 1.4 Setup the project

Once the provisioning is finished, the environment will have all the necessary packages including `apache`, `php`, `mysql`, etc. Run the following commands to setup necessary configuration, permissions and dependencies:

```shell
# ssh into the development environment
vagrant ssh

# change directory into helper scripts directory
cd /vagrant/scripts/

# run the automated script to complete the setup
./setup-vagrant.sh 
```
## 2. Server Install
### 2.x Request Entity Too Large
You may get a error message "Request Entity Too Large" if your flat file is larger than the default size of 8 Meg. To increase this open the /etc/php.ini and change the post_max_size = 8M set it to an amount larger than the file you are trying to import.

## 3. Creating Collections and Importing Flat files
### 3.x Flat File Storage
Once uploaded the flat files are stored in the following location /vagrant/src/project-css/storage/app/flatfiles/
under vagrant this folder gets mapped to /var/www/html/project-css/storage/app/flatfiles/
### 3.x Database File Storage
Files associated to a table need to be manually uploaded to /vagrant/src/project-css/storage/app/{tablename}. If there are subfolders they can be included in the folder as well along with the files.

## 4.x Development Notes
### 4.x Running PHPUnit
To run phpunit tests make sure your in the /src/project-css folder and run vendor/bin/phpunit to get the coverage html (useful during development) run vendor/bin/phpunit --coverage-html=coverage.
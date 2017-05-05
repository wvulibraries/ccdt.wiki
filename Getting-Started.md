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

# change directory to laravel root
cd /var/www/html/project-css/

# update the laravel dependencies 
composer update

# create environment file if it doesn't exist and generate a key
cp .env.example .env
php artisan key:generate


# update the following lines in .env file
DB_DATABASE=css      
DB_USERNAME=mountaineer
DB_PASSWORD=mountaineer

# change directory into helper scripts directory
cd /vagrant/scripts/

# run the automated script to complete the setup
./setup.sh 
```



## 2. Server Install
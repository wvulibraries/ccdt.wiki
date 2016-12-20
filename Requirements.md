Following are requirements for deploying this project both locally and production server. 

## Local Install

1. **Virtual Environment:** `Vagrant` is a virtual development environment. [Installation instructions](https://www.vagrantup.com/docs/installation/) for vagrant can be found [here](https://www.vagrantup.com/docs/installation/).


## Server Install

1. **Operating System:** Any Linux based server preferably `CentOS 7`. 
1. **Environment:** Following are required packages and tools. However, you can use [bootstrap.sh](https://github.com/wvulibraries/rockefeller-css/blob/master/bootstrap.sh) included in the project to automate the installation for `CentOS` based systems:
  1. Apache
  1. MySQL
  1. Laravel Framework
    1. PHP >5.6
    1. OpenSSL PHP Extension
    1. PDO PHP Extension
    1. Mbstring PHP Extension
    1. Tokenizer PHP Extension
    1. XML PHP Extension
  1. Node.js
  1. gulp-cli
  1. git
  1. composer
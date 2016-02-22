## Setting up theCourseForum

Welcome to theCourseForum (tCF)! This guide will take you from environmental setup to deployment.

#### Operating System

We recommend a native Unix system to develop in due to graphical concerns, memory usage, and CPU allocation. However, for those brave enough to deal with VMs, the same environmental setup steps will apply.

Any flavor of Unix can do, ranging from the popular Ubuntu to more obscure distros. The remaining directions in this guide will assume a distro using APT (Advanced Packaging Tool) as a packaging manager. Use the appropriate packaging manager for your system and substitute the corresponding command, e.g. "apt-get" for Debian and Ubuntu, or "yum" for CentOS and RedHat.

Most installation commands through packaging managers will need to be ran as superuser, or root. As running a superuser shell (i.e. "su") can be dangerous, some OSes will disallow this (Ubuntu comes to mind - see [Enabling su on Ubuntu](http://www.thegeekstuff.com/2009/09/ubuntu-tips-how-to-login-using-su-command-su-gives-authentication-failure-error-message/)). Therefore, most packaging commands will be prefixed with "sudo".

Mac OS X users will have most of their dependencies installed through external sources downloaded from the Internet or through Xcode (App Store). Command-line alternatives such as homebrew exist as well, to be used with plenty of google-fu.

#### Versioning Control (Git)

Although named Github after Git, Github can and does support SVN as versioning control. However, tCF operates under Git. As Github serves as the remote repository, local development instances will need to install the Git client locally.

#### Mac

[git-scm.com/download/mac](git-scm.com/download/mac)

#### Ubuntu/Debian

`$ sudo apt-get install git`

### Rails
#### Install curl 

Note: Macs should have this already

`$ sudo apt-get install curl`

#### Install RVM (Ruby Version Manager)

`$ \curl -L https://get.rvm.io | bash -s stable`

`$ source ~/.rvm/scripts/rvm`
* Macs can skip this?

` $ rvm requirements`

Mac’s may need to install/update Xcode

Mac’s also need to install Homebrew and other dependencies

* `$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`

* `$ brew install libtool libxslt libksba openssl`

#### Install Ruby

` $ rvm install 2.0.0`

`$ rvm use 2.0.0`

#### Install Rails

` $ gem install rails -v 4.0.0`

### Edit ~/.bashrc (Ubuntu/Debian)

`cd ~/`

`nano .bashrc`
* or use your favorite text editor

Add this line to the file somewhere:
* `[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"`
* Makes it so that you don’t need to run `source ~/.rvm/scripts/rvm` each time you start up a terminal

### MySQL
#### Mac OS X

`$ brew install mysql`

OR Install through the package?
* [https://dev.mysql.com/doc/refman/5.0/en/macosx-installation.html](https://dev.mysql.com/doc/refman/5.0/en/macosx-installation.html)

#### Ubuntu/Debian

`$ sudo apt-get install libmysqlclient-dev`

`$ sudo apt-get install mysql-server`
* Give it a password for the root user, will reference it as `$DB_PW`

### Other Dependencies

#### Ubuntu/Debian

`$ sudo apt-get install libqtwebkit-dev`
* Needed for `capybara-webkit` gem for testing

### Set up the Git Repository

`$ git clone https://github.com/thecourseforum/theCourseForum`

`$ cd theCourseForum`

`$ git checkout master`

* Switches to master branch

### Set up the local instance

`$ bundle install`

You may have to install libgmp3-dev for the json gem to install properly

`sudo apt-get install libgmp3-dev`

`$ cp config/database.yml.skel config/database.yml`
* Add `$DB_PW` to password fields in database.yml 

`$ cp config/initializers/devise.rb.example config/initializers/devise.rb`
* Add `config.secret_key = "mysecretkey1234"` to devise.rb

`$ touch config/initializers/secret_token.rb`
* Add `TheCourseForum::Application.config.secret_key_base = "othersecretkey1234"`

`$ cp config/application.yml.example config/application.yml`
* Needed for global environment variables from `figaro` gem

`$ rake db:setup`

### Start the server!
`$ rails s`
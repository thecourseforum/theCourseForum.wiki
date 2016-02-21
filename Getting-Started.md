## Setting up theCourseForum - Newer
* Git
* Sublime
* RVM
* Ruby
* Rails
* MySQL
* Xcode (Mac only)
* Homebrew (Mac only)

#### Mac
1. Go to [installrails.com](http://installrails.com/steps/choose_os_version) and follow the tutorial
2. Install **mysql** by following [this](http://stackoverflow.com/questions/4359131/brew-install-mysql-on-mac-os/6378429#6378429) stackoverflow answer

_TroubleShooting_
* The infamous MySQL socket error. See [here](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-10-yosemite/) 

#### Linux (Ubuntu/Debian)
1. Install [sublime 3](http://askubuntu.com/questions/172698/how-do-i-install-sublime-text-2-3) 
2. Go to http://railsapps.github.io/installrubyonrails-ubuntu.html and follow the tutorial. When you get to 'Databases for Rails', install the **mysql** database <br>
`$ sudo apt-get install libmysqlclient-dev` <br>
`$ sudo apt-get install mysql-server` <br>
* Give it a password for the root user, will reference it as `$DB_PW`

#### Windows
Use Cloud9. https://c9.io/  <br>
Dual boot guide for [Windows 10](http://linux.about.com/od/howtos/tp/How-To-Install-Ubuntu-Linux-On-Windows-10-In-24-Steps.htm)  <br>
Dual boot guide for [Windows 8.1](http://linux.about.com/od/LinuxNewbieDesktopGuide/ss/The-Ultimate-Windows-81-And-Ubuntu-Dual-Boot-Guide.htm)



#### Setting up the local instance
`$ cd theCourseForum/` <br>
`$ bundle install` <br>

`$ cp config/database.yml.skel config/database.yml`
* Add `$DB_PW` to password fields in database.yml
* Verify that the socket field has a correct path!!!

`$ cp config/initializers/devise.rb.example config/initializers/devise.rb`
* Add `config.secret_key = "mysecretkey1234"` to devise.rb  (this is already in the example)

`$ touch config/initializers/secret_token.rb`
* Add `TheCourseForum::Application.config.secret_key_base = "othersecretkey1234"`

`$ cp config/application.yml.example config/application.yml`
* Needed for global environment variables from `figaro` gem


#### Set up Your Database
- Log onto phpmyadmin -> http://phpmyadmin.thecourseforum.com/
- Expand _thecourse_ tab on the left
- Expand _beta_ and click the **thecourse_beta** database
- Click Export and to download **thecourse_beta.sql**
- Repeat these steps for the **thecourse_production** database
- You should now have **thecourse_beta.sql** and **thecourse_production.sql** in your `~/Downloads/` directory

Verify that mysql is installed
`$ mysql --version` <br>
`mysql  Ver 14.14 Distrib 5.6.26, for osx10.8 (x86_64) using  EditLine wrapper` <br>

Log in to mysql and set up the databases
`$ cd ~/Downloads/` <br>
`$ mysql -u root -p` <br>
`[Enter your password]` <br>
`$ show databases;` <br>
If you already have thecourseforum_development and/or thecourseforum_production databases, drop them <br>
Else, skip these next two commands <br>
`$ drop database thecourseforum_development;` <br>
`$ drop database thecourseforum_production;` <br>

`$ create database thecourseforum_development;` <br>
`$ create database thecourseforum_production;` <br>

`$ use thecourseforum_production;` <br>
`$ source thecourseforum_production.sql` <br>

`$ use thecourseforum_development;` <br>
`$ source thecourseforum_beta.sql` <br>

Exit mysql
`ctrl-D`

### Start the server!
`$ rails s`

<br>
<br>
<br>
<br>

## Setting up theCourseForum - Older

### Git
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

* `$ brew install libtool libxslt libksba penssl`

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

`$ git checkout development`

* Switches to development branch

### Set up the local instance

`$ bundle install`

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
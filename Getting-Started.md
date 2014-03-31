# Setting up theCourseForum

## Git
### Mac

[git-scm.com/download/mac](git-scm.com/download/mac)

### Ubuntu/Debian

`$ sudo apt-get install git`

## Rails
### Install curl 

Note: Macs should have this already

`$ sudo apt-get install curl`

### Install RVM (Ruby Version Manager)

`$ \curl -L https://get.rvm.io | bash -s stable`

`$ source ~/.rvm/scripts/rvm`

` $ rvm requirements`

Mac’s may need to install/update Xcode

Mac’s also need to install Homebrew and other dependencies

* `$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`

* `$ brew install libtool libxslt libksba penssl`

### Install Ruby

` $ rvm install 2.0.0`

`$ rvm use 2.0.0`

### Install Rails

` $ gem install rails -v 4.0.0`

## Add to .bashrc (Ubuntu/Debian)

`[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm“`
* Makes it so that you don’t need to run `source ~/.rvm/scripts/rvm` each time you start up a terminal

>     parse_git_branch() {
>       git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
>     }
>     
>     export PS1="\[\033[1;32m\]\u@\h \[\033[1;34m\]\w\[\033[36m\]\$(parse_git_branch)\[\033[1;34m\] $ \`[\033[0m\]"

* Adds git branch name to terminal in git repos. 
* Not necessary, but nice

## MySQL
### Mac OS X

`$ brew install mysql`

OR Install through the package?
* [https://dev.mysql.com/doc/refman/5.0/en/macosx-installation.html](https://dev.mysql.com/doc/refman/5.0/en/macosx-installation.html)

### Ubuntu/Debian

`$ sudo apt-get install libmysqlclient-dev`

`$ sudo apt-get install mysql-server`
* Give it a password for the root user, will reference it as `$DB_PW`

## Set up the Git Repository

`$ git clone https://github.com/thecourseforum/theCourseForum`

`$ cd theCourseforum`

`$ git checkout development`

* Switches to development branch

## Set up the local instance

`$ bundle install`

`$ cp config/database.yml.skel config/database.yml`
* Add `$DB_PW` to password fields in database.yml 

`$ cp config/initializers/devise.rb.example config/initializers/devise.rb`
* Add config.secret_key = ‘mysecretkey1234’ to devise.rb

`$ touch config/initializers/secret_token.rb`
* Add TheCourseForum::Application.config.secret_key_base = ‘othersecretkey1234’

`$ rake db:setup`

## Start the server!
`$ rails s`
This guide is for those attended the Intro to Rails course on September 10th, 2015. This will show you how to set up Ruby on Rails on three different operating systems. Please do these steps before arriving! This will require an internet connection to set up. 

## Option 1: Nitrous.IO

[Nitrious.IO](https://www.nitrous.io/) is a quick way to set up a Rails Environment through an online virtual machine. Just sign up for an account, select Ruby on Rails, and your environment is all set up! 

The only issue with this is that it relies on an internet connection, and it should be fine with HackCville's internet, but if you want something more stable, try Option #2. 

Once you've opened the IDE, run `rails new ForumLight`. This will generate an base Rails application under the name "ForumLight", which is the name of the application we will be developing (a lighter version of theCourseForum). 

The only reason I ask that you do it on your own is to save some time. This will install a bunch of stuff, and I don't want everyone using up HackCville's bandwidth. 

## Option 2: Rails-Dev-Box

### Step 1: Download and install git

#### Windows & Mac OS X

[http://git-scm.com/](http://git-scm.com/)

* When you get to the screen with three options (something like Git Bash only, add to Windows terminal, and a third one with red text (don't do this one)), I usually do the second one. 

#### Ubuntu

`sudo apt-get install git`

### Step 2: Install your favorite text editor. 

You'll need some form of a text editor to develop anything. If you already have a favorite, great! If not, I recommend [Sublime Text](http://www.sublimetext.com/2). Version 2 or 3 is fine, I personally use the beta for ST3. Technially, ST is not free, but they have an unlimited trial period. I recommend purchasing it if you like it! 

### Step 3: Set up Ruby and Rails.

#### Windows (and either of the other OSs too if you don't want to do natively)

Developing Ruby on Rails in Windows can be a pain. Many dependencies will have trouble installing, and many of Rails's modules (called gems) are not fully compatible with Windows. So this guide will run through how to set up an Ubuntu image through [rails-dev-box](https://github.com/rails/rails-dev-box) that you can develop using Windows. 

1. [Download and install VirtualBox](https://www.virtualbox.org/wiki/Downloads). VirtualBox is a virtualization software package. It basically simulates other operating systems on your current OS.  

2. [Download and install Vagrant](https://www.vagrantup.com/downloads.html). Vagrant is basically a wrapper for VirtualBox for creating and configuring virtual environments. 

3. Clone the [rails-dev-box repository](https://github.com/rails/rails-dev-box). 

   Start by opening a terminal or the Git Bash that installed with git. 

   Run the command `git clone https://github.com/rails/rails-dev-box.git`

4. Change directory into the folder: `cd rails-dev-box` 

5. Set up the image using Vagrant. Run the command: `vagrant up`

6. Once that is completed, you can connect to the image by running `vagrant ssh`

7. Install rails: `gem install --no-rdoc --no-ri rails`. This will install rails without the documentation, because it take FOREVER to install, and you never really use it. If you really want it, you can run it without the `--no-rdoc --no-ri` flags. 

You have successfully set up the development environment! Vagrant mirrors the `rails-dev-box` folder in Windows to the `/vagrant` folder in the development environment. So in the image you'll want to change directory into this folder: `cd /vagrant`

To shutdown this image, just press CTRL+D to logout, then once you're back in the Windows side, run `vagrant halt` to turn it off. To restart, just run `vagrant up` again. 

#### Mac OS X

If you don't want to do this natively, you can follow the Windows instructions above. 

NOTE: I don't have a lot of experience with Mac OS. This is what I think will work, but please [send me an email](mailto:tjd5at@virginia.edu) if this doesn't work, or if there were extra steps you needed to take. 

1. Install / Update XCode
   
   I believe you do this through the App Store. 

2. Install Ruby Version Manager (RVM)
   
   `\curl -L https://get.rvm.io | bash -s stable`

   `rvm requirements`   

3. Install Ruby 2.1.1

   `rvm install 2.1.1`

   `rvm use 2.1.1`

4. Install Rails

   `gem install --no-rdoc --no-ri rails`

   If you really want the documentation that takes forever to install, you can run it without the `--no-rdoc --no-ri` flags.
 
#### Ubuntu

1. Install curl (if you don't already have it)

   `sudo apt-get install curl`

2. Install Ruby Version Manager (RVM)

   `\curl -L https://get.rvm.io | bash -s stable`

   `source ~/.rvm/scripts/rvm`

   `rvm requirements`

3. Install Ruby 2.1.1

   `rvm install 2.1.1`

   `rvm use 2.1.1`

4. Install Rails

   `gem install --no-rdoc --no-ri rails`

   If you really want the documentation that takes forever to install, you can run it without the `--no-rdoc --no-ri` flags.

5. Edit ~/.bashrc

   `cd ~/`

   `nano .bashrc`
   * or use your favorite text editor

   Add this line to the file somewhere: `[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"`
   * Makes it so that you don’t need to run source ~/.rvm/scripts/rvm each time you start up a terminal

### Step 4: Create the initial Rails app. 

While in the `/vagrant` folder in the dev environment, or wherever on Mac OS X or Ubuntu if you installed Rails natively, run `rails new ForumLight`. This will generate an base Rails application under the name "ForumLight", which is the name of the application we will be developing (a lighter version of theCourseForum). 

The only reason I ask that you do it on your own is to save some time. This will install a bunch of stuff, and I don't want everyone using up HackCville's bandwidth. 

## For Everyone

### Mentally Prepare! 

You're all set up and ready to go! 

I will be assuming you have a basic understanding of HTML. If you want some practice, [Codecademy](http://www.codecademy.com/tracks/web) is a great place to start!

If any of the setup didn't make any sense, or you just have some general questions, feel free to [email me](mailto:tjd5at@virginia.edu), or ask during the course. I'm no Rails expert by any means, but I will try to answer any questions you may have.  

Thanks for coming! 

\- Justin

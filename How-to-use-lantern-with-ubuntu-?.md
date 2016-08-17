   You can download .deb file from the code part..

   Then pls. check if you have installed these sources:
   1. Custom fork of Go is currently required. We'll eventually switch to Go 1.7 which supports what we need due to this.
   2. An OSX or Linux host. Building on Windows is only partially supported with the help of Cygwin.
   3. Git - brew install git, 'apt-get install git, etc'
   4. GNU Make
   5. Nodejs & NPM
   6. GNU C Library (linux only) - apt-get install libc6-dev-i386, etc
       type 'Gulp - npm i gulp-cli -g' to install

  The type 'sudo gdebi lantern-installer-beta-64-bit.deb' to finish the installation.
  What? there's no gdebi? sudo apt-get..
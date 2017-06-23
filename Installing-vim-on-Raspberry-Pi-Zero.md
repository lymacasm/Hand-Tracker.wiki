# Overview
I've found that the out-of-the-box `apt-get` tool fails to install vim with our setup, so you'll need to update it if you want vim. Note that while the pi comes equipped with vi, vim is much better, so here's how to get it!
# Steps
1. Open command line on raspberry pi and run `sudo apt-get update`
2. Run `sudo apt-get install vim`
3. When asked to confirm download, type `y` to confirm
# Make vim look pretty
1. Open command line on raspberry pi and run `cd` to get to `/home/pi/`
2. Type `vim .vimrc` to create new file
3. In the new file, type the following:  
```
syntax on
set number

set expandtab
set tabstop=4
set list
set backup
```
4. Type `:wq` to save the file
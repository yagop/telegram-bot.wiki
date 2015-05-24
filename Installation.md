### Set up a user
If you are connecting via SSH to a VPS, chances are you are logged in as root. `tg` (telegram-cli) doesn't run if you try to run it as root, so we need to set up a new user:
```bash
useradd telegram-bot
useradd telegram-bot sudo
```
The first `useradd` command should set up user info eg. password.

Now close the SSH session and log in to the new user that you set up (or logout and back in).

## Installation
### Dependencies
If you are on debian, use the following commands:
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev libjansson-dev make unzip git redis-server
```
Else either check out [vysheng/tg/README.md#installation](https://github.com/vysheng/tg/blob/master/README.md#installation) or install the packages manually:
```
libreadline-dev
libconfig-dev
libssl-dev
lua5.2
liblua5.2-dev
libevent-dev
libjansson-dev
make
unzip
git
redis-server (might be redis)
```
### Bot installation
```bash
cd $HOME
git clone https://github.com/yagop/telegram-bot.git
cd telegram-bot
./launch.sh install
./launch.sh # Will ask you for a phone number & confirmation code.
```
### One command
To install everything on this page (except new user) in one command on debian-based distros, use: (useful for VPS deployment)
```sh
sudo apt-get update; sudo apt-get upgrade -y --force-yes; sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev libjansson-dev make unzip git redis-server -y --force-yes && git clone https://github.com/yagop/telegram-bot.git && cd telegram-bot && ./launch.sh install && ./launch.sh
```
After running that command, leave the VPS for a few minutes (depends on the speed of the VPS) to download and compile everything and when you come back you should just have to enter your phone number :smile: 
sudo apt-get update

sudo apt-get install git

wget https://github.com/git/git/archive/master.zip -o git.zip

sudo apt-get install zip

unzip master.zip

cd git-*

apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev

make prefix=/usr/local all

sudo make prefix=/usr/local install

git config --global user.name "susanpray"

git config --global user.email "susanpray@hotmail.com"

git config --list

编辑配置信息


nano ~/.gitconfig 


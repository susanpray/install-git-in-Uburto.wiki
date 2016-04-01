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

 ssh-keygen -C 'susanpray@hotmail.com' -t rsa   


cat /root/.ssh/id_rsa.pub

#上传公钥

在 github.com 的界面中 选择右上角的 Account Settings，然后选择 SSH Public Keys ，选择新加。


Title 可以随便命名，Key 的内容拷贝自 ~/.ssh/id_rsa.pub 中的内容，完成后，可以再使用


ssh -v git@github.com 
  
进行测试。看到下面的信息表示验证成功。

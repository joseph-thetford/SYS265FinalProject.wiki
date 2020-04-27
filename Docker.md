## Install Docker on Docker01-group2
* _sudo apt update_
* _sudo apt install apt-transport-https ca-certificates curl software-properties-common_
* _curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_
* _sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"_
* _sudo apt update_
* _apt-cache policy docker-ce_
* _sudo apt install docker-ce_
* _sudo systemctl status docker_ # to see if it's running
* _apt install docker-compose_

## Add user to the docker group
* _sudo usermod -aG docker ${USER}_
* _su - ${USER}_
* _id-nG_

## Install httpd with Docker
* _docker pull httpd_
* _mkdir httpd # in docker home directory_ 
* _cd httpd_
* _docker run -dit --name my-httpd2 -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4_
* _ufw allow 8080/tcp_ # to allow port 8080 traffic

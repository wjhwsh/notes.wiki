
  1. install java1. 
 * curl -O -v -j -k -L -H "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u74-b02/jdk-8u74-linux-x64.rpm
 * yum localinstall jdk-8u74-linux-x64.rpm
*  echo "export JAVA_HOME=/usr/java/jdk1.8.0_74" > /etc/profile.d/jdk.sh
*  echo "export PATH=$JAVA_HOME/bin:$PATH" >> /etc/profile.d/jdk.sh
*  source /etc/profile.d/jdk.sh
  2.install elasticsearch 2.2.0
   curl -L -O https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-2.2.0.rpm
   yum -y localinstall elasticsearch-2.2.0.rpm
  https://www.elastic.co/guide/en/beats/libbeat/1.1/elasticsearch-installation.html
  Edit /etc/elasticsearch/elasticsearch.yml to set network.host:0.0.0.0

http://www.lxway.com/548684214.htm
 
  yum install epel-release
  yum -y install nodejs
  yum -y install ant
  yum install nginx
  nginx:https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7
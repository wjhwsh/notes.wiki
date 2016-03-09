1. Install Java JDK
wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u73-b02/jdk-8u73-linux-x64.rpm

2. Setup JAVA_HOME
Create file "java.sh" in /etc/profile.d with contents:
export JAVA_HOME=/usr/java/jdk1.8.0_73
export PATH=$PATH:$JAVA_HOME/bin

3. Install Ant 1.9.6
wget http://mirror.sdunix.com/apache//ant/binaries/apache-ant-1.9.6-bin.tar.gz
wget http://mirror.sdunix.com/apache//ant/binaries/apache-ant-1.9.6-bin.tar.gz
sudo tar xvfz apache-ant-1.9.6-bin.tar.gz 
sudo mv apache-ant-1.9.6 ant
vi /etc/profile.d/ant.sh
Inside ant.sh:
   export ANT_HOME=/opt/ant
   export PATH=$PATH:$ANT_HOME/bin

3. Install HBase
sudo wget http://archive.apache.org/dist/hbase/hbase-0.98.8/hbase-0.98.8-hadoop2-bin.tar.gz
sudo tar xvzf hbase-0.98.8-hadoop2-bin.tar.gz
edit /conf/hbase-site.xml
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/testuser/zookeeper</value>
  </property>
</configuration>

4. Instal elasticsearch
 sudo wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.2.0/elasticsearch-2.2.0.tar.gz
 sudo tar xvfz elasticsearch-2.2.0.tar.gz 
5.follow NutchTutorial
6.change indexer-elasticsearch plugin src to support elasticsearch 2.2.0.



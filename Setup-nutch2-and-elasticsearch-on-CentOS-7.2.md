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

Start HBase:
  cd hbase
  sudo bin/start-hbase.sh
4. Install elasticsearch
download RPM, https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/rpm/elasticsearch/2.2.0/elasticsearch-2.2.0.rpm
yum -y localinstall elasticsearch-2.2.0.rpm
sudo systemctl enable elasticsearch.service
sudo service elasticsearch start
curl http://localhost:9200

5. Config Nutch

$NUTCH_HOME/conf/nutch-site.xml
add the following to support elasticsearch

<configuration>
<property>
 <name>storage.data.store.class</name>
 <value>org.apache.gora.hbase.store.HBaseStore</value>
 <description>Default class for storing data</description>
</property>
<property>
 <name>http.agent.name</name>
 <value>Nutch</value>
</property>
<property>
  <name>plugin.includes</name>
  <value>protocol-http|urlfilter-regex|parse-(html|tika)|index-(basic|anchor)|indexer-elastic|scoring-opic|urlnormalizer-(pass|regex|basic)</value>
  <description>Regular expression naming plugin directory names to
  include.  Any plugin not matching this expression is excluded.
  In any case you need at least include the nutch-extensionpoints plugin. By
  default Nutch includes crawling just HTML and plain text via HTTP,
  and basic indexing and search plugins. In order to use HTTPS please enable
  protocol-httpclient, but be aware of possible intermittent problems with the
  underlying commons-httpclient library.
  </description>
</property>sticsearch properties -->

<property>
  <name>elastic.host</name>
  <value>localhost</value>
  <description>The hostname to send documents to using TransportClient. Either host
  and port must be defined or cluster.</description>
</property>

<property>
  <name>elastic.port</name>
  <value>9300</value>
  <description>
  </description>
</property>

<property>
  <name>elastic.cluster</name>
  <value>elasticsearch</value>
  <description>The cluster name to discover. Either host and potr must be defined
  or cluster.</description>
</property>

<property>
  <name>elastic.index</name>
  <value>nutch</value>
  <description>Default index to send documents to.</description>
</property>

<property>
  <name>elastic.max.bulk.docs</name>
  <value>250</value>
  <description>Maximum size of the bulk in number of documents.</description>
</property>

<property>
  <name>elastic.max.bulk.size</name>
  <value>2500500</value>
  <description>Maximum size of the bulk in bytes.</description>
</property>
</configuration>

$NUTCH_HOME/ivy/ivy.xml
   uncommend lines: 
      <dependency org="org.apache.gora" name="gora-hbase" rev="0.6.1" conf="*->default" /> 
   add lines just below the above line:    
      <dependency org="org.apache.hbase" name="hbase-common" rev="0.98.8-hadoop2" conf="*->default" />
   update to use guava version 18.0
      <dependency org="com.google.guava" name="guava" rev="18.0" />

$NUTCH_HOME/conf/gora.properties
   gora.datastore.default=org.apache.gora.hbase.store.HBaseStore
   gora.datastore.autocreateschema=true
   gora.datastore.scanner.caching=1000
   
Change elasticsearch plugin src to support elasticsearch 2.20 and add new dependency
1. Upgrade elasticsearch dependency in src/plugin/indexer-elastic/ivy.xml
$NUTCH_HOME/src/plugin/indexer-elastic/ivy.xml
<dependencies>
    <dependency org="org.elasticsearch" name="elasticsearch"
      rev="2.2.0" conf="*->default" />
  </dependencies>

2. Upgrade the Elasticsearch specific dependencies in src/plugin/indexer-elastic/plugin.xml
   To get the list of dependencies and their versions execute:
   $ ant -f ./build-ivy.xml
   $ ls lib/

$NUTCH_HOME/src/plugin/indexer-elastic/plugin.xml
<runtime>
    <library name="indexer-elastic.jar">
      <export name="*" />
    </library>
   
    <library name="commons-cli-1.3.1.jar"/>
    <library name="compress-lzf-1.0.2.jar"/>
    <library name="elasticsearch-2.2.0.jar"/>
    <library name="guava-18.0.jar"/>
    <library name="HdrHistogram-2.1.6.jar"/>
    <library name="hppc-0.7.1.jar"/>
    <library name="jackson-core-2.6.2.jar"/>
    <library name="jackson-dataformat-cbor-2.6.2.jar"/>
    <library name="jackson-dataformat-smile-2.6.2.jar"/>
    <library name="jackson-dataformat-yaml-2.6.2.jar"/>
    <library name="joda-convert-1.2.jar"/>
    <library name="joda-time-2.8.2.jar"/>
    <library name="jsr166e-1.1.0.jar"/>
    <library name="lucene-analyzers-common-5.4.1.jar"/>
    <library name="lucene-backward-codecs-5.4.1.jar"/>
    <library name="lucene-core-5.4.1.jar"/>
    <library name="lucene-grouping-5.4.1.jar"/>
    <library name="lucene-highlighter-5.4.1.jar"/>
    <library name="lucene-join-5.4.1.jar"/>
    <library name="lucene-memory-5.4.1.jar"/>
    <library name="lucene-misc-5.4.1.jar"/>
    <library name="lucene-queries-5.4.1.jar"/>
    <library name="lucene-queryparser-5.4.1.jar"/>
    <library name="lucene-sandbox-5.4.1.jar"/>
    <library name="lucene-spatial3d-5.4.1.jar"/>
    <library name="lucene-spatial-5.4.1.jar"/>
    <library name="lucene-suggest-5.4.1.jar"/>
    <library name="netty-3.10.5.Final.jar"/>
    <library name="securesm-1.0.jar"/>
    <library name="snakeyaml-1.15.jar"/>
    <library name="spatial4j-0.5.jar"/>
    <library name="t-digest-3.0.jar"/>
  </runtime>

sudo ant runtime




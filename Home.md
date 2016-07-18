Follow the instructions to set up the system, downloading wiki dump and extracting the dump.

1) git clone git://github.com/dbpedia/extraction-framework.git
2) INSTALL OPENJDK

a)sudo add-apt-repository ppa:openjdk-r/ppa   
b)sudo apt-get update    
c)sudo apt-get install openjdk-8-jdk   
d)sudo update-alternatives --config java   
e)sudo update-alternatives --config javac       
f)java -version      //for checking    


3)
Download MAVEN 3.3.9 from website, unzip and paste in /usr/share

Set up environment variable    
	export PATH=/usr/share/maven/bin:$PATH    


##################################################
For permanent addition:

echo "export PATH=/usr/share/apache-maven-3.3.9/bin:$PATH" >> ./bashrc    

echo "export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64" >> ./bashrc    

source /home/ramkarnani/.bashrc                        //for refreshing
##################################################

4)
Download and Set up intellij idea

Change the home directory for Maven --> Go to File->Settings > Settings > Search for Maven and then set the directory as Home directory for Maven.

Set the M2_HOME environment variable in ./bashrc    


5) Extracting dbpedia

mvn clean install      //it would take some time, so wait and don't work in an haphazard manner


a)If issues arisis because of openjdk-8, execute the following command:    
	update-ca-certificates -f    

cd dump/    
Modify the files in dump and execute following commands:    
	../run download config=download.minimal.properties    
	../run extraction config=extraction.default.properties    

b)
Ontology    
	cd ../core
	../run download-ontology

c)
Mappings    
	cd ../core
	../run download-mappings

d)    
Change Settings    
	cd ../core    
	../run generate-settings    


6) For building Apache Spark - Go to spark directory and set up all the environment variables(look at the spark guide) and execute the following command:

sbt/sbt	assembly/



7) Install Wikipedia_Extractor(Google it!)

Downloading and Extracting the dump:  

wget http://download.wikimedia.org/itwiki/latest/itwiki-latest-pages-articles.xml.bz2
python WikiExtractor.py -cb 250K -o extracted itwiki-latest-pages-articles.xml.bz2

8) Install RDFLib(Google it!)
# Installation
## Requirements
* Java OpenJDK 8 (Obligatory)
* Apache Maven 3.8.1 (Or latest version)
* Alfresco Maven SDK 3.1.0 (No download necessary)

And that's it! For the IDE, I'm using VSCode with java and maven integration.

### Install Java on linux
1. Open a terminal and run:
```
sudo apt update
sudo apt install openjdk-8-jdk openjdk-8-jre
```

2. Add java to path editing `/etc/profile`. Add at the end:
```
#JAVA_HOME
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
export JAVA_HOME
export PATH
```

### Install Maven on linux
Once you have installed java 8, you can install maven by:
1. Download maven latest version from [here.](https://maven.apache.org/download.cgi)
2. Extract it in `/opt/apache-maven-3.8.2`
3. Add maven to the path again by editing `/etc/profile`. Add at the end:
```
# Maven environment Variable
export M2_HOME=/opt/apache-maven-3.8.2
export M2=$M2_HOME/bin
export MAVEN_OPTS=-Xms256m
export PATH=$M2:$PATH
```

## Install Alfresco Community
The full Alfresco Community 5.2.e can be downloaded [here.](https://sourceforge.net/projects/alfresco/files/Alfresco%20201707%20Community/)

### Make a virtual environment
For development purposes, it's strongly advised that you test your code in a virtual environment, you could use Virtual box or VMWare.

## Install Alfresco all-in-one SDK 3.1.0

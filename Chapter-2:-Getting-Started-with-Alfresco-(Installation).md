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
* export M2=$M2_HOME/bin
* export MAVEN_OPTS=-Xms256m
export PATH=$M2:$PATH
```

## Install Alfresco Community
The full Alfresco Community 5.2.e can be downloaded [here.](https://sourceforge.net/projects/alfresco/files/Alfresco%20201707%20Community/)

### Make a virtual environment
For development purposes, it's strongly advised that you test your code in a virtual environment, you could use Virtual box or VMWare.

## Setting up Alfresco all-in-one SDK 3.1.0
Maven can download different elements from Alfresco, depending on what the development should focus. For now, we will focus on the all-in-one SDK. The all-in-one comes with a bare-bones version of Alfresco, which comes with the share and repository parts. You don't even need to install Alfresco to run it.

To get it, follow these steps:
1. Run: 
```
mvn archetype:generate -DgroupId=com.someco -DartifactId=alfresco -Dfilter=org.alfresco:
```
Choose the SDK 3.1.0 and the option for the all-in-one. The artifactId corresponds to the project name and the groupId is the development company.

The first time that you run this command, it will take some time since it needs to download all the necessary elements to run Alfresco.

2. **Generate AMPs instead of JARs**: Edit the `pom.xml` file to . Uncomment the plugin section with `maven-assembly-plugin`. 

3. **Disable debug mode**: The debug mode enables a menu for javascript debug elements such as the javascript console. Since we will use the Log4j logger (see the book section), we will disable it to enhance performance.

Edit `alfresco-share-jar/src/test/resources/share/share-config-custom.xml` and set client debug and autologging to false:
```
<!-- Global config section -->
<config replace="true">
    <flags>
        <!--
           Developer debugging setting to turn on DEBUG mode for client scripts in the browser
        -->
        <client-debug>false</client-debug>
        <!--
           LOGGING can always be toggled at runtime when in DEBUG mode (Ctrl, Ctrl, Shift, Shift).
           This flag automatically activates logging on page load.
        -->
        <client-debug-autologging>false</client-debug-autologging>
    </flags>
</config>
```

4. Build the project using maven:
```
mvn clean install -DskipTests
```
You can use maven with other purposes:
* mvn clean: delete all compiled artifacts that Maven created.
* mvn install: install the AMP into your local Maven repository.
* -DskipTests: Skip the tests.
* mvn package: build the project, run the unit tests and package the AMP, you can run:

So, when you add new things to the project, you don't need to run `mvn install` again, just use 
```
mvn clean package -DskipTests=True
```

5. Finally, you can run Alfresco by executing:
```
./run.sh
```
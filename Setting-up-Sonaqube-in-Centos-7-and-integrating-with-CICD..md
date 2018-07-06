# Introduction.
SonarQube is an open source tool for static code analysis. It is written in Java and supports integration with multiple databases and can easily be integrated in to the CICD pipeline of any organization. It has the capabilities to continuously inspect the code in multiple programming languages, provide analysis reports of the bugs, vulnerabilities and code smells identified to enhance the quality of a software product.


## Setting up Sonarqube Server.
As the first step need to set up a sonarqube instance in a centos 7 environment.
Login to the **Centos-7** and Change user to root.

### 1. Download and install latest java if not already installed.
Download the Oracle SE JDK RPM package by typing:
```
wget --no-cookies --no-check-certificate --header "Cookie:oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u171-b11/512cd62ec5174c3487ac17c61aaa89e8/jdk-8u171-linux-x64.rpm"
```
```
yum -y localinstall jdk-8u171-linux-x64.rpm
```
```
java -version
```
or else can install the open-jdk 1.8.
```
yum install java-1.8.0-openjdk
```
```
java -version
```

### 2. Create new user for sonar and the install directory.
**SonarQube has a limitaion with built in elasticsearch that it can not start as root**. Because of this installation and configuration must do with the user sonar.
```
adduser sonar
```
```
mkdir /softwares/sonar
chown -R sonar:sonar /softwares/sonar
```
```
su sonar
```

### 3. Download and Unzip the latest build from **https://www.sonarqube.org/downloads/**
Current latest version is 7.2.1 and the LTS version is 6.7.4
6.7.4 LTS is preferred for this installation. 
```
wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-6.7.4.zip
```
```
sudo unzip sonarqube-6.7.4.zip -d /softwares/sonar
```
```
mv /softwares/sonar/sonarqube-6.7.4 /softwares/sonar/sonarqube
```

### 4. Install postgresql.
SonarQube has a inbuilt database for evaluation purposes. When in production mode need to have a separate database connected to it provide stability and long term storage support.
In this installation postgresql has been selected.

Switch back to root by typing exit command.

Download the packages.
```
rpm -Uvh https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
```
```
yum -y install postgresql96-server postgresql96-contrib
```
```
/usr/pgsql-9.6/bin/postgresql96-setup initdb
```
Edit the **/var/lib/pgsql/9.6/data/pg_hba.conf** to enable MD5-based authentication.
```
vim /var/lib/pgsql/9.6/data/pg_hba.conf
```
Find the following set of lines.
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            ident
# IPv6 local connections:
host    all             all             ::1/128                 ident
```
And change peer to trust and idnet to md5. Once updated, the configuration should look like the one shown below.
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```
Start PostgreSQL server and enable it to start automatically at boot time by running:
```
sudo systemctl start postgresql
sudo systemctl enable postgresql
```
Change the password for the default PostgreSQL user.
```
sudo passwd postgres
```
Switch to the postgres user.
```
su - postgres
```
Create a new user in postgresql by typing:
```
createuser sonar
```
Switch to the PostgreSQL shell.
```
psql
```
Set a password for the newly created user for SonarQube database.
```
ALTER USER sonar WITH ENCRYPTED password '<sonar-password>';
```
Here need to substitute ``<sonar-password>``  with a desirable password.

Create a new database for PostgreSQL database by executing:
```
CREATE DATABASE sonar OWNER sonar;
```
Exit from the psql shell:
```
\q
```
Switch back to the sudo user by running the exit command.

### 5. Configure sonarQube.
Change to sonar user.
```
su sonar
```
Open the SonarQube configuration file.
```
vim /opt/sonarqube/conf/sonar.properties
```
Find the following lines.
```
#sonar.jdbc.username=
#sonar.jdbc.password=
```
Uncomment and provide the PostgreSQL username and password which set above. It should look like:
```
sonar.jdbc.username=sonar
sonar.jdbc.password=<sonar-password>
```
Next, find:
```
#sonar.jdbc.url=jdbc:postgresql://localhost/sonar
```
Uncomment the line. 
Next, Find:
```
#sonar.web.host=
```
Uncomment and add the ip of the centos-7 server.
```
sonar.web.host=192.168.1.100
```
This way it can be accessible by other people in the network.
Next find:
```
#sonar.web.port=
```
Uncomment and add the port which sonarqube should run. By default it runs on port 9000.
```
sonar.web.port=9000
```
If configured to listen on port 80 
```
sonar.web.port=80
```
In this case default port 9000 is selected.

Save the file and exit from the editor.


### 6. Setting up SonarQube as a service.
SonarQube can be started directly using the startup script provided in the installer package. As a matter of convenience, you should setup a Systemd unit file for SonarQube.
```
sudo vim /etc/systemd/system/sonar.service
```
Populate the file with:
```
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
User=sonar
Group=sonar
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
Restart=always

[Install]
WantedBy=multi-user.target
```
Change back to root by typing exit command and start the application by running:
```
systemctl start sonar
```
Enable the SonarQube service to automatically start at boot time.
```
systemctl enable sonar
```
To check if the service is running, run:
```
systemctl status sonar
```

### 7. Configure firewall
Allow the required HTTP port through the system firewall.
Login as root and execute:
```
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
systemctl start sonar
```

Need to disable SELinux:
```
sudo setenforce 0
```
SonarQube is installed on server, access the dashboard at the following address.

http://192.168.1.100:9000

## Integrating Sonarqube Server with CICD pipeline for Java Projects.

### Analyzing Maven Projects.

Need to add follwing sonar plugin to the **pom.xml** file
```
<plugin>
   <groupId>org.codehaus.mojo</groupId>
   <artifactId>sonar-maven-plugin</artifactId>
   <version>3.4.1.1168</version>
</plugin>
```
Following properties also need to add in to the **pom.xml** file
```                    
<sonar.host.url>http://192.168.1.100:9000</sonar.host.url>
```

If it is not feasible adding these entries in **pom.xml** these properties can be also included in **~/.m2/settings.xml** file.
```
<profile>
      <id>openncp</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
            <sonar.host.url>http://192.168.1.100:9000</sonar.host.url>
      </properties>
</profile>
```

### Analyzing Gradle Projects.
Need to add following dependancy to the buildscript tag in **build.gradle** file.
```
buildscript {
    repositories {
        ...
        maven {
            url "https://plugins.gradle.org/m2/"
        }
    }
dependencies {
    classpath 'org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:2.6'
    }
}
```
```
apply plugin: 'org.sonarqube'
```
```
sonarqube {
  	properties {
    	property "sonar.projectName", gradle.name
    	property "sonar.projectKey", project.group+ ":" + gradle.name
        property 'sonar.host.url','http://192.168.1.100:9000/'
 	}
}
```

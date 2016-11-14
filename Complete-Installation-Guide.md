1. [Install CE-Store](https://github.com/ce-store/science-library/wiki/Complete-Installation-Guide#installing-ce-store-on-new-server)
2. [Populate CE-Store with Science Library data](https://github.com/ce-store/science-library/wiki/Complete-Installation-Guide#populate-ce-store-with-science-library-data)
3. [Install Science Library](https://github.com/ce-store/science-library/wiki/Complete-Installation-Guide#install-science-library-on-new-server)

These instructions assume you're starting with a new server. If you already have completed some of the steps, eg. already installed Java, feel free to skip those steps.

# Installing CE-Store
> Example code provided for an Ubuntu server

### Install Requirements

* Install Git

  `sudo apt-get install git`

* Install Java (JDK)
  
  `sudo apt-get install default-jdk`

* Set JAVA_HOME environment variable
  
  To find out which Java options you have installed:

  `sudo update-alternatives --config java`

  Then set the JDK you want to the JAVA_HOME variable in /etc/environment

  `sudo vi /etc/environment`

  Add the line `JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"`

  Check JAVA_HOME has been set using `echo $JAVA_HOME`

* Install Maven

  `sudo apt-get install maven`

### Clone, Install and Run

* Clone CE-Store
  
  `git clone https://github.com/ce-store/ce-store`

* CD into CE-Store directory

  `cd ce-store`

* Install CE-Store

  `mvn install`

* Run CE-Store

  `mvn tomcat:run`

  You can run CE-Store in the background on an Ubuntu server using paranthesis:

  `(mvn tomcat:run &)`

  CE-Store should be available on `<YOUR-SERVER>:8080/ce-store`

# Populate CE-Store with Science Library data
> Example code provided for an Ubuntu server

* Clone sample data from Science Library Data

  `git clone https://github.com/ce-store/sl-data.git`

* Go to CE-Store Engineering panel (`YOUR_SERVER:8080/ce-store/ui`)

... TODO

# Install Science Library
> Example code provided for an Ubuntu server

### Install Requirements

* Install Node
  `curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -`
  `sudo apt-get install -y nodejs`

### Clone, Install and Run

* Clone Science Library

  `git clone https://github.com/ce-store/science-library`

* Install dependencies using npm and bower
  
  ```
  npm install
  sudo npm install -g bower
  sudo npm install -g grunt-cli
  sudo npm install -g forever
  bower install
  ```

* Update URL home and server endpoints in `app/services/urls.js` to your server's URL

  `vi app/scripts/services/urls.js`

* Set environment to production

  `export NODE_ENV=production`

* Build the production version of the Science Library

  `grunt`

* Run the Science Library with Forever

  `forever start server.js`

  The Science Library should be available on `<YOUR-SERVER>:3000`

  To view running processes:

  `forever list`

  To stop running process:

  `forever stop <ID|UID|PID>`

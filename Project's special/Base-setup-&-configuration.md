# Base setup & configuration

1. **Git.**
Download and [install Git](https://git-scm.com/install/windows).
2. **Java JDK.**
You need the Java JDK to compile Java code. Install any Java JDK 11, for example [Temurin® JDK 21](https://adoptium.net/temurin/releases?version=21&os=any&arch=any).
3. **NodeJS.**
To work with scripts and styles, we will need to have [NodeJS](https://nodejs.org/en/download) installed (look for "get a prebuilt Node.js").

## Tomcat

1. To Run Java EE application, we use Tomcat 11 server.
2. Download and unpack [Tomcat 11 Core](https://tomcat.apache.org/download-11.cgi) (`zip` file) to any location on your PC.

## Download project

### Through IDE

In Eclipse and IntelliJ you can use the integrated GIT client to clone and import the project.

### Manually

1. Generate your SSH key and/or add it to GitLab account https://github.com/settings/keys
2. Go to the directory where you want to save the project
3. Clone repository using SSH `git clone git@github.com:l3s-learnweb/learnweb.git`

## Local properties

1. Go to `src/main/resources` copy `.env.example` to `.env`
2. Update variables according to your needs, read comments in the file

## Setup your IDE

- [Continue with Eclipse](Environment/Eclipse)
- [Continue with Intellij IDEA](Environment/IntelliJ-IDEA)

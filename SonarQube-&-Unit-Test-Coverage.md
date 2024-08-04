# SonarQube vs SonarLint

SonarQube is a central server that processes full analyses (triggered by the various SonarQube Scanners). Its purpose is to give a 360° vision of the quality of your code base. For this, it analyzes all the source lines of your project on a regular basis.

SonarLint lives only in the IDE (IntelliJ, Eclipse and Visual Studio). Its purpose is to give instantaneous feedback as you type your code. For this, it concentrates on what code you are adding or updating.

SonarLint has a set of default parsing rules. SonarQube also, but allows create new rules and associate them to each language.

![image](https://github.com/user-attachments/assets/d332f908-e5dd-47af-adb4-b3faab46d183)

# Install SonarLint intellij plugin

To install this plugin in your IntelliJ IDE:
Go to File > Settings > Plugins

![image](https://github.com/user-attachments/assets/db149d33-a9d2-4ec6-8a04-4a1643a67b09)

# Install SonarQube on local 

* [Download](https://www.sonarqube.org/downloads/) the SonarQube Community Edition.

As a non-root user, unzip it, let's say in C:\sonarqube or /opt/sonarqube.

As a non-root user, start the SonarQube Server:

On Windows, execute:

C:\sonarqube\bin\windows-x86-xx\StartSonar.bat

On other operating systems, as a non-root user execute:

/opt/sonarqube/bin/[OS]/sonar.sh console

* If your instance fails to start, check your [logs](https://docs.sonarqube.org/latest/setup/troubleshooting/) to find the cause.
* Log in to http://localhost:9000/ with System Administrator credentials (login=admin, password=admin).
* Demo: build sonar on gradle - gradle sonarqube










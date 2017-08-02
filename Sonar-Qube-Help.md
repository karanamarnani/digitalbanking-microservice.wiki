SonarQube installation

Download sonar from below URL (Latest 6.2) URL :https://www.sonarqube.org/downloads/
Unzip and go to the below folder structure (For windows) sonarqube-6.2\bin\windows-x86-64
click or start from cmd propmpt on the below(For windows) StartSonar.bat
Verify the running with below URL http://localhost:9000
Add Sonar plugin to Eclipse

Add Sonar plugin to eclipse/STS - Help ->Install new software URL : http://downloads.sonarsource.com/eclipse/eclipse/

Add running Sonar server to eclipse Sonar servers

Windows->preferences ->Sonar Qube-> server -> Click edit and test connection with below un/pass Default un/pass - admin/admin

Association with project

Run as maven goal : sonar:sonar

Viewing your project in SonarQube

http://localhost:9000/projects
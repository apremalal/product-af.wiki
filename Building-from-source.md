#Pre-requisite 
* git 1.9 or above
* Maven 3X

#Configuring Maven

Add following environment parameter to avoid OutOfMemory issues in maven.

`export MAVEN_OPTS="-Xms1024m -Xmx4096m -XX:MaxPermSize=1024m"`

NOTE : you could adjust the values according to your memory resources.
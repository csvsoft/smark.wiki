## Development Environment
* Java 8 JDK
* Maven 3
* Scala 2.11

## Pull Out Code
```shell
 git clone https://github.com/csvsoft/smark.git
```
You will get three modules:
* smark-core: The smark core library 
* smark-builder: A web applicaiton to help build spark applications.
* smark-northwind : A sample smark application for demo/test.

## Build
```
cd smark-core
mvn install
cd smark-builder
mvn compile
```

## Create Application Repository
The smark application repository is a storage place that stores all smark application specifications, for now one of current implementations is file system based repository.
Each smark application specification is defined in a xml file.
Create a directory for smark application repository, and then copy the sample northwind specification to the location:
```bash
cp smark-northwind/src/main/resources/NorthWind.xml <yourAppRepoDir>/testUser1/
```
Change the repo location in the smark-build/src/main/resources/application.properties
```properties
smarkapp.repo.dir=<yourAppRepoDir>
```
## Run Smark Builder
```
mvn spring-boot:run
```
Check browser with : http://localhost:8080/

You are ready to have fun now...





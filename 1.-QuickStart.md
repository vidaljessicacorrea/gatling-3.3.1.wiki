This project was created following the instructions from [gatling](https://gatling.io/) page. 

# How to run the examples

1) Clone the repo:

```
git clone git@github.com:vidaljessicacorrea/gatling-3.3.1.git

cd gatling-3.3.1
```

2) Run maven command

`    mvn gatling:test -Dgatling.simulationClass=simulation.BasicSimulation`

I changed defaults parameters from pom file:

My source directory is setting on 

`<sourceDirectory>src/main/scala</sourceDirectory>`

The gatling config also I changed
```
         <plugin>
                <groupId>io.gatling</groupId>
                <artifactId>gatling-maven-plugin</artifactId>
                <version>${gatling-plugin.version}</version>
                <configuration>
                    <disableCompiler>false</disableCompiler>
                    <simulationsFolder>${project.basedir}/src/main/scala</simulationsFolder>
                    <resourcesFolder>${project.basedir}/src/test/resources</resourcesFolder>
                    <resultsFolder>${project.basedir}/target/gatling</resultsFolder>
                    <noReports>${noReports}</noReports>
                </configuration>
            </plugin>
```
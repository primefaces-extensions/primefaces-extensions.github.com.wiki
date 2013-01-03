Please migrate from http://code.google.com/p/primefaces-extensions/wiki/GettingStarted
* [Dependencies](#deps)
 * [Maven users](#mavenusers)
 * [Other users](#otherusers)
* [Build from source](#buildsource)
* [Using facelets](#facelets)
* [Configuration](#config)
 * [Compressed vs. uncompressed resources](#resource_comp)
 * [Appending current version to resource URLs](#resource_urls)

<h2 id="deps">Dependencies</h2>
<h3 id="mavenusers">Maven users</h3>
No extra repositories are needed to be configured in pom.xml. PrimeFaces Extensions project is available in the Maven Central repository. The last released version can be determined by [searching in the Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions). Add this dependency to your pom.xml.
```xml
<dependencies>
    ...    
    <dependency>
        <groupId>org.primefaces.extensions</groupId>
        <artifactId>primefaces-extensions</artifactId>
        <version>0.6.2</version>
    </dependency>
    ...
</dependencies>
```
Dependency to the PrimeFaces is defined as a transitive dependency, so that there isn't need to include it explicitly. But make sure that you have the PrimeFaces repository in your pom.xml as described [here](http://www.primefaces.org/downloads.html). This is necessary because PrimeFaces' JAR file is not available in the Maven central repository.

It is also possible to exclude the transitive dependency to the PrimeFaces core project and use another version than version defined by this transitive dependency. This can be done with dependencyManagement tag. Example:
```xml
<dependencyManagement>
    ...    
    <dependency>
        <groupId>org.primefaces.extensions</groupId>
        <artifactId>primefaces-extensions</artifactId>
        <version>0.6.2</version>
    </dependency>
    <dependency>
        <groupId>org.primefaces</groupId>
        <artifactId>primefaces</artifactId>
        <version>3.4.2</version>
    </dependency>
    ...
</dependencyManagement>
```
To see current project's dependency tree, execute this Maven command in the project's root folder.
```
mvn dependency:tree
```
If you plan to use CKEditor or CodeMirror components, add necessary dependencies to CKEditor's or CodeMirror's resources please.
```xml
<dependency>
    <groupId>org.primefaces.extensions</groupId>
    <artifactId>resources-ckeditor</artifactId>
    <version>0.6.2</version>
</dependency>

<dependency>
    <groupId>org.primefaces.extensions</groupId>
    <artifactId>resources-codemirror</artifactId>
    <version>0.6.2</version>
</dependency>
```
Such resources are placed in separate JAR files because they are really big and optional. We have decided to keep the core JAR file for PrimeFaces Extensions lightweight.

<h3 id="otherusers">Other users</h3>
* Add current PrimeFaces JAR file to your project from this [download section](http://www.primefaces.org/downloads.html).
* Add the last PrimeFaces Extensions JAR file to your project from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions).
* Add [Apache Commons Lang3](http://commons.apache.org/lang/) to your project if it's not in classpath.
* Add Gson JAR file to your project from the [Gson homepage](http://code.google.com/p/google-gson/) (optional).
* Add the last JAR file for CKEditor if you need from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions) (optional).
* Add the last JAR file for CodeMirror if you need from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions) (optional).

<h2 id="buildsource">Build from source</h2>
<h2 id="facelets">Using facelets</h2>
<h2 id="config">Configuration</h2>
<h3 id="resource_comp">Compressed vs. uncompressed resources</h3>
<h3 id="resource_urls">Appending current version to resource URLs</h3>
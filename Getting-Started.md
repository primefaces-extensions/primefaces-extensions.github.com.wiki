* [Dependencies](#deps)
 * [Maven users](#mavenusers)
 * [Other users](#otherusers)
* [Build from source](#buildsource)
 * [Prerequisites](#prerequisites)
 * [Clone and run it](#cloneandrun)
* [Using in facelets](#facelets)
* [Configuration](#config)
 * [Compressed vs. uncompressed resources](#resource_comp)
 * [Appending current version to resource URLs](#resource_urls)

<h2 id="deps">Dependencies</h2>
<h3 id="mavenusers">Maven users</h3>
No extra repositories are needed to be configured in `pom.xml`. PrimeFaces Extensions project is available in the Maven Central repository. The last released version can be determined by [searching in the Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions). Add this dependency to your `pom.xml`.
```xml
<dependencies>
    ...    
    <dependency>
        <groupId>org.primefaces.extensions</groupId>
        <artifactId>primefaces-extensions</artifactId>
        <version>0.6.3</version>
    </dependency>
    ...
</dependencies>
```
Dependency to the PrimeFaces is defined as a transitive dependency, so that there isn't need to include it explicitly. But make sure that you have the PrimeFaces repository in your pom.xml as described [here](http://www.primefaces.org/downloads.html). This is necessary because PrimeFaces' JAR file is not available in the Maven central repository.

It is also possible to exclude the transitive dependency to the PrimeFaces core project and use another version than version defined by this transitive dependency. This can be done with `dependencyManagement` tag. Example:
```xml
<dependencyManagement>
    ...    
    <dependency>
        <groupId>org.primefaces.extensions</groupId>
        <artifactId>primefaces-extensions</artifactId>
        <version>0.6.3</version>
    </dependency>
    <dependency>
        <groupId>org.primefaces</groupId>
        <artifactId>primefaces</artifactId>
        <version>3.5</version>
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
    <version>0.6.3</version>
</dependency>

<dependency>
    <groupId>org.primefaces.extensions</groupId>
    <artifactId>resources-codemirror</artifactId>
    <version>0.6.3</version>
</dependency>
```
Such resources are placed in separate JAR files because they are really big and optional. We have decided to keep the core JAR file for PrimeFaces Extensions lightweight.
For the Exporter component, the following additional dependencies are required.Also we need to add few exclusions which are not required for PDF Exporter.  
```xml
<dependency>
    <groupId>com.lowagie</groupId>
    <artifactId>itext</artifactId>
    <version>2.1.7</version>
    <exclusions>
           <exclusion>
                <groupId>bouncycastle</groupId>
                <artifactId>bcprov-jdk14</artifactId>
           </exclusion>
           <exclusion>
                <groupId>bouncycastle</groupId>
                <artifactId>bcmail-jdk14</artifactId>
           </exclusion>
           <exclusion>
                <groupId>org.bouncycastle</groupId>
                <artifactId>bctsp-jdk14</artifactId>
           </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi</artifactId>
    <version>3.9</version>
</dependency>
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>3.9</version>
</dependency>
```

<h3 id="otherusers">Other users</h3>
* Add current PrimeFaces JAR file to your project from this [download section](http://www.primefaces.org/downloads.html).
* Add the last PrimeFaces Extensions JAR file to your project from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions).
* Add [Apache Commons Lang3](http://commons.apache.org/lang/) to your project if it's not in classpath.
* Add Gson JAR file to your project from the [Gson homepage](http://code.google.com/p/google-gson/) (optional).
* Add the last JAR file for CKEditor if you need from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions) (optional).
* Add the last JAR file for CodeMirror if you need from the [Maven Central repository](http://search.maven.org/#search|ga|1|primefaces-extensions) (optional).
* Add Exporter dependencies [Apache POI](http://poi.apache.org/) and [iText](http://itextpdf.com/) if you use the Exporter component.

New snapshots and releases are uploaded to the [public Sonatype's repository](https://oss.sonatype.org/content/groups/public/org/primefaces/extensions/) so that everybody can download them from there. Maven users should configure this repository in a project's ```pom.xml``` to be able to use SNAPSHOTs.
```
<repositories>
  <repository>
    <id>sonatype-oss-public</id>
    <url>https://oss.sonatype.org/content/groups/public/</url>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```

<h2 id="buildsource">Build from source</h2>
<h3 id="prerequisites">Prerequisites</h3>
* Install Git as described in the [Pro Git book](http://git-scm.com/book/en/Getting-Started-Installing-Git).
* Install [Maven 2 or 3](http://maven.apache.org/) if you don't have it as this project is a Maven based project.

<h3 id="cloneandrun">Clone and run it</h3>
All available repositories with sub-projects are listed [on the start page](https://github.com/primefaces-extensions). Open your console / terminal window and clone one or many repositories you need with
```
git clone git://github.com/primefaces-extensions/master-pom.git
git clone git://github.com/primefaces-extensions/core.git
git clone git://github.com/primefaces-extensions/resources-ckeditor.git
git clone git://github.com/primefaces-extensions/resources-codemirror.git
git clone git://github.com/primefaces-extensions/showcase.git
```
The master-pom (in the `master-pom` folder) should be built at first because it contains required dependencies across all sub-projects. After that every sub-project can be compiled and installed into local repository. Open your console / terminal window, go to the root folder of a project you need and type the following command
```
mvn install
```
Showcase is prepared to run with Jetty 8 server. To run it with JSF Mojarra implementation, go to the cloned showcase project (in the `showcase` folder) and type in the console / terminal window
```
mvn jetty:run
```
To run it with JSF MyFaces implementation, type
```
mvn jetty:run -Pmyfaces
```
This starts Jetty server and the showcase is available under the following URL in a web browser:
```
http://localhost:8080/primeext-showcase/
```
Jetty will continue to run until you stop it with a `<Ctrl+C>` in the console / terminal window where it is running.
<h2 id="facelets">Using in facelets</h2>
Add the following namespace to your facelets pages.
```
xmlns:pe="http://primefaces.org/ui/extensions"
```
You are done. You can use PrimeFaces Extensions as follows:
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:f="http://java.sun.com/jsf/core"
      xmlns:h="http://java.sun.com/jsf/html"
      xmlns:ui="http://java.sun.com/jsf/facelets"
      xmlns:pe="http://primefaces.org/ui/extensions">
<f:view contentType="text/html" locale="en">
    <pe:head title="PrimeFaces Extensions - ShowCase" shortcutIcon="#{request.contextPath}/favicon.ico">
        <f:facet name="first">
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/>
            <meta http-equiv="pragma" content="no-cache"/>
            <meta http-equiv="cache-control" content="no-cache"/>
            <meta http-equiv="expires" content="0"/>
        </f:facet>
    </pe:head>
    <h:body>
        <pe:layout options="#{layoutController.layoutOptions}">
            <pe:layoutPane position="north">
                <ui:insert name="header"/>
            </pe:layoutPane>
            <h:form>
                <ui:insert name="center"/>
                <pe:layoutPane position="south">
                    <ui:insert name="footer"/>
                </pe:layoutPane>
            </h:form>
        </pe:layout>
    </h:body>
</f:view>
</html>
```
<h2 id="config">Configuration</h2>
<h3 id="resource_comp">Compressed vs. uncompressed resources</h3>
Resources (CSS, JavaScript files) in the delivered JAR files are compressed and uncompressed. PrimeFaces Extensions streams down compressed resources for the JSF ProjectStage "Production" and it streams down uncompressed resources for the ProjectStage "Development". This allows to debug resources and report issues more efficient. JSF ProjectStage can be configured in `web.xml` by context parameter `javax.faces.PROJECT_STAGE`. It's also possible to use compressed resources with the ProjectStage "Development". In this case you need to have a special configuration parameter in `web.xml`.
```
<context-param>
    <param-name>org.primefaces.extensions.DELIVER_UNCOMPRESSED_RESOURCES</param-name>
    <param-value>false</param-value>
</context-param>
```
Default value of the parameter `org.primefaces.extensions.DELIVER_UNCOMPRESSED_RESOURCES` is `true`.
<h3 id="resource_urls">Appending current version to resource URLs</h3>
PrimeFaces removed their resource handling since the 3.3 version. That means, no version number is appended to PrimeFaces resource URLs. If you set the following parameter to true, the current version will be appended to all resource URLs.
```
<context-param>
    <param-name>org.primefaces.extensions.WRAP_PRIME_FACES_RESOURCES</param-name>
    <param-value>true</param-value>
</context-param>
```
This feature allows to prevent resource caching in browser across different library versions. Default value of the parameter `org.primefaces.extensions.WRAP_PRIME_FACES_RESOURCES` is false.
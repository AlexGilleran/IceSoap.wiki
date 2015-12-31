# From Maven Central #
## Gradle
Add to your gradle build:
```
compile 'com.alexgilleran:icesoap:1.1.0'
```
## Maven
Or if you're still using maven, add the following to your pom.xml file in `<dependencies>`:

```
<dependency>
    <groupId>com.alexgilleran</groupId>
    <artifactId>icesoap</artifactId>
    <type>jar</type>
    <version>1.1.0</version>
</dependency>
```

# Using without Maven #
If you want to include the jars manually:

The latest version is v1.1.0:
  * [Jar with Dependencies](https://oss.sonatype.org/content/repositories/releases/com/alexgilleran/icesoap/1.1.0/icesoap-1.1.0-jar-with-dependencies.jar) This has IceSoap bundled with Jaxen, which it uses for XPath resolution - unless you're already using Jaxen for something, get this.
  * [Javadoc Jar](https://oss.sonatype.org/content/repositories/releases/com/alexgilleran/icesoap/1.1.0/icesoap-1.1.0-javadoc.jar) Contains the javadoc for the code
  * [Sources Jar](https://oss.sonatype.org/content/repositories/releases/com/alexgilleran/icesoap/1.1.0/icesoap-1.1.0-sources.jar) Contains the sources for the code
  * [Jar Without Dependencies](https://oss.sonatype.org/content/repositories/releases/com/alexgilleran/icesoap/1.1.0/icesoap-1.1.0.jar) Use this if you've already got Jaxen on the build path.

Previous versions of IceSoap can be found on [Sonatype](https://oss.sonatype.org/content/repositories/releases/com/alexgilleran/icesoap/).
# Potential incompatibilities
- **JDK version changes**\
Since JDK9, new version string schema is introduced by [JEP 223](http://openjdk.java.net/jeps/223), which put changes to `java -version` output and system properties. Some legacy version-checking code may have to be rewritten to support this new schema.

- **Removed internal APIs**\
[JEP 260](http://openjdk.java.net/jeps/260) has hidden most of the JDK internal APIs from Java developers since JDK9, you may have to adjust your code to adapt, especially for `Unsafe`.

- **GC logging**\
Command line options and output format of GC logs have changed, tools and libraries depending on GC log format may have to be updated. See [JEP 271](http://openjdk.java.net/jeps/271) for more information

- **Removed JavaEE APIs and CORBA modules**\
Java EE and CORBA modules have been removed by [JEP 320](http://openjdk.java.net/jeps/320), if your project depends on such APIs, you may want to check [Jarkata EE](https://jakarta.ee/release/) project for upgrading.

- **JDK directory layout changed**\
There's no `JDK/jre` directory any more.

> You can find more information on [JDK9 Release Notes](https://www.oracle.com/technetwork/java/javase/9all-relnotes-3704433.html#JSERN109) and [JDK11 Release Notes](https://www.oracle.com/technetwork/java/javase/11-relnotes-5012447.html)

# Known libraries that support Dragonwell 11

> If a software supports Java11, it definitely supports Dragonwell 11

| name | minimum version |
| --- | --- |
| Spring Boot | 2.1.0 |
| Spring | 5.1 |
| Intellij | 2019.1 |
| Eclipse | 4.9 |
| Tomcat | 9.0 |
| Jetty | 9.4.13 |
| Netty | 4.1.30 |
| Maven | 3.5.0 |
| Maven compiler plugin | 3.8.0 |
| Gradle | 5.0 |
| ASM | 7.0 |
| Guava | 19.0 |

> Please let us know if you have more libraries to add here.

# Tools to help
- `jdeps` has been included in JDK8 (`jdk8/bin/jdeps`) to help with resolving module dependencies, usage of JDK internal APIs, etc. Please check out [its documentation](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/jdeps.html) for detailed usage.
- IBM has provided [Migration Toolkit for Application Binaries](https://developer.ibm.com/wasdev/downloads/#asset/tools-Migration_Toolkit_for_Application_Binaries), please checkout this [guide](https://developer.ibm.com/tutorials/migration-to-java-11-made-easy/) for detail steps.

# References
* [From Java8 to Java 11, Stephen Colebourne](https://blog.joda.org/2018/09/from-java-8-to-java-11.html)

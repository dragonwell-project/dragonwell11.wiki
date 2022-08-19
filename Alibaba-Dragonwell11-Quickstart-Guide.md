Document to help the users to get started with the Alibaba Dragonwell 11.

Alibaba Dragonwell is a "friendly fork" under the same licensing terms as the upstream OpenJDK project. Alibaba Dragonwell is available in two editions(starting with 11.0.16.12):
* Alibaba Dragonwell Standard Edition: OpenJDK upstream based and have more enhancements, including bug-fixing, security patches, tooling support, etc.
* Alibaba Dragonwell Extended Edition: everything in the standard edition, plus: extra customized/significant features optimized for the cloud and widely used in Alibaba's production environment. 

Both Alibaba Dragonwell 11 editions pass the comprehensive Eclipse AQAvit quality assurance test suite to provide a stable and high-quality Java engine for your applications. 

# Component versions
## Standard Edition
The standard edition installer package names provide platform and Java version information in the following formats:
Alibaba_Dragonwell_Standard-jdk_\<Alibaba Dragonwell level>\_\<architecture>\_\<operating system>.\<extension>

For example, the Alibaba Dragonwell Standard Edition for Linux on the aarch64 platform, Alibaba Dragonwell version 11.0.16.12.8, has the following package name: Alibaba_Dragonwell_Standard_jdk-11.0.16.12.8_aarch64_linux.tar.gz

Run the java -version command to check whether you use the java executable from a standard edition. The following example shows the output from standard edition:
```
openjdk version "11.0.16.12" 2022-07-19
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-11.0.16.12+8-GA (build 11.0.16.12+8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-11.0.16.12+8-GA (build 11.0.16.12+8, mixed mode)
```
## Extended Edition
The extended edition installer package names provide platform and Java version information in the following formats:
Alibaba_Dragonwell_Extended-jdk_\<Alibaba Dragonwell level>\_\<architecture>\_\<operating system>.\<extension>

For example, the Alibaba Dragonwell Extended Edition for Linux on the aarch64 platform, Alibaba Dragonwell version 11.0.16.12.8, has the following package name: Alibaba_Dragonwell_Extended_jdk-11.0.16.12.8_aarch64_linux.tar.gz

Run the java -version command to check whether you use the java executable from an extended edition. The following example shows the output from extended edition:
```
openjdk version "11.0.16.12" 2022-07-19
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.16.12+8-GA (build 11.0.16.12+8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.16.12+8-GA (build 11.0.16.12+8, mixed mode)
```
# Downloading packages
Navigate to the [Alibaba Dragonwell download](https://github.com/alibaba/dragonwell11/wiki/Mirrors-for-download-(%E4%B8%8B%E8%BD%BD%E9%95%9C%E5%83%8F)) page, select a version and choose a package from the available platforms. 

# Release information
Release information is available in the [Standard Edition Release Notes](https://github.com/alibaba/dragonwell11/wiki/Alibaba-Dragonwell-11-Standard-Edition-Release-Notes) and 
[Extended Edition Release Notes](https://github.com/alibaba/dragonwell11/wiki/Alibaba-Dragonwell-11-Extended-Edition-Release-Notes) pages.

# Introduction
Over the years, more than a billion lines of Java code have been written in Alibaba. While adopting OpenJDK to run these applications, we have found a need to customize it specifically for large-scale Java application deployments. Our customization has been well tested in our environment. We are now contributing some of our work into the Java community.

Alibaba Dragonwell, as a downstream version of OpenJDK, is the in-house OpenJDK implementation at Alibaba. It is optimized for online e-commerce, financial and logistics applications running on 100,000+ servers. Alibaba Dragonwell is the engine that runs these distributed Java applications in extreme scaling.

Alibaba Dragonwell is certified as compatible with the Java SE standard. The current release supports Linux/x86_64 platform only.

Alibaba Dragonwell is a "friendly fork" under the same licensing terms as the upstream OpenJDK project. Alibaba is committed to collaborate closely with the OpenJDK community. We intend to bring as many customized features as possible from Alibaba Dragonwell to the upstream.

# Using Alibaba Dragonwell 11
> Alibaba Dragonwell 11 JDK currently supports Linux/x86_64 platform only.

### Installation
Two options to install Alibaba Dragonwell 11 are described below.

- Option 1: Download and install pre-built Alibaba Dragonwell
  - You may download a pre-built Alibaba Dragonwell JDK from its GitHub page: https://github.com/alibaba/dragonwell11/releases
  - Uncompress the package to the installation directory.
- Option 2: Install via YUM
(Please stay tuned, will be available soon)
Supports RedHat, CentOS, and AliOS only. 
  - Add Aliyun's RPM repository to your /etc/repos.d/.
  - Install Alibaba Dragonwell using YUM: `yum install dragonwell-11`

### Enable Alibaba Dragonwell for Java applications.  
To enable Alibaba Dragonwell JDK for your application, simply set `JAVA_HOME` to point to the installation directory of Alibaba Dragonwell.

# JFR Object Profiling
> Download JMC tools: [Linux](https://dragonwell.oss-cn-shanghai.aliyuncs.com/11/linux/x64/11.0.5.1-preview/org.openjdk.jmc-linux.gtk.x86_64.tar.gz), [OSX](https://dragonwell.oss-cn-shanghai.aliyuncs.com/11/linux/x64/11.0.5.1-preview/org.openjdk.jmc-macosx.cocoa.x86_64.tar.gz), [Windows](https://dragonwell.oss-cn-shanghai.aliyuncs.com/11/linux/x64/11.0.5.1-preview/org.openjdk.jmc-win32.win32.x86_64.zip)

Add `-XX:FlightRecorderOptions=sampleobjectallocations=true` to enable this feature. This feature uses the numbers of objects created newly in C2 by the current thread as the basis of sampling, users can use `-XX:FlightRecorderOptions=sampleobjectallocations=true,objectallocationssamplinginterval=512` to set the interval, default value is 1024.  
And generate the JFR dump file by the following steps: 
1. Use `jcmd <pid> JFR.start settings=ObjectProfiling.jfc name=MyRecording` to start a JFR recording, the following content needs to be contained in ObjectProfiling.jfc: 
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration version="2.0">
  <event name="jdk.OptoInstanceObjectAllocation">
    <setting name="enabled">true</setting>
  </event>
  <event name="jdk.OptoArrayObjectAllocation">
    <setting name="enabled">true</setting>
  </event>
</configuration>
```
2. Use `jcmd <pid> JFR.stop name=MyRecording filename=dump.jfr` to generator JFR dump file.

Users can use JMC to parse the dump file and analyze the hot path of objects created newly. In order to more intuitive analysis，we also provide the JMC builds enhanced by us：  

Add object profiling tab, it's clear to identify the hot objects.
[[https://github.com/alibaba/dragonwell8/wiki/images/object_profiling_tab.png | ]]

Enhance the function of flame view to support calculating weights by allocation size:
[[https://github.com/alibaba/dragonwell8/wiki/images/object_profiling_flame_graph.png | ]]

> How to open flame view:  
> 1.Go to Window | Show View | Other...  
> 2.Select Mission Control / Flame View  

# Serviceability
1. Mini-Heapdump support
With Alibaba Dragonwell you may dump partial Java heap by omitting the content of all primitive type arrays.
A new option `mini` is added to the sub-command `-dump` of `jmap` tool.
An example:
`jmap -dump:live,mini,format=b,file=heap121.bin  <PID>`

2. -XX:ArrayAllocationWarningSize=<size>
The flag will print the calling stack of an array allocation if the allocation size is greater than the ArrayAllocationWarningSize. The default value is 512M, this flag could be enabled by jinfo:
```
// print the allocation stack if more than 1M array allocated.
jinfo -flag ArrayAllocationWarningSize=1048576 <pid>
// back to default value(512M)
jinfo -flag ArrayAllocationWarningSize=536870912 <pid>
```

# Support
Please take a look at Alibaba Dragonwell FAQ for support.
Or send mail to dragonwell_use@googlegroups.com for more help.
Or you may scan QR code below with DingTalk to join the group chat.

[[https://github.com/alibaba/dragonwell8/wiki/images/dingtalk_group_QR.png|Dingtalk group "Dragonwell User Support"]]
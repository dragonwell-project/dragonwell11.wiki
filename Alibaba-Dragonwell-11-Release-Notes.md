# 11.0.5.1-preview
```
openjdk version "11.0.5.1-preview" 2019-12-29
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.5.1-preview+7)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.5.1-preview+7, mixed mode)
```

## JFR
- Added object allocation profiling support in JFR and you can use `-XX:FlightRecorderOptions=sampleobjectallocations=true` to enable this feature, which allows to sample object allocation(instance or array) in C2 compiler and two new sampling JFR events, OptoInstanceObjectAllocation and OptoArrayObjectAllocation are added to trace object allocation once the target sample is hit, which is configured by `objectallocationssamplinginterval` option. The user can use JMC to analyze the hot path of object allocation. Please reference the user guide for more details.

## Serviceability
- Added new option `-XX:ArrayAllocationWarningSize=<size>` to print the calling stack of an array allocation whose size beyond the `ArrayAllocationWarningSize`, the default value of this option is `512M`. It can be changed by `jinfo`.
- Added new option `-mini` to sub-command dump of `jmap` tool to skip the content of primitive type arrays in heapdump. See `jmap -help` for more information.

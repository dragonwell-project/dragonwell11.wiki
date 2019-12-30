# 11.0.5.1-preview

## JFR
- Added Object profiling support in JFR and use `-XX:FlightRecorderOptions=sampleobjectallocations=true` to enable it.In the current version, this feature can sample the allocation of new objects(instance or array) in C2 and will send JFR events(OptoInstanceObjectAllocation or OptoArrayObjectAllocation) to trace it once hit the sampling interval. Use JMC to analyze the hot path of new objects. Please reference the user guide for more details.

## Serviceability
- Added new option `-XX:ArrayAllocationWarningSize=<size>` to print the calling stack of an array allocation whose size beyond the `ArrayAllocationWarningSize`, the default value of this option is `512M`. It can be changed by `jinfo`.
- Added new option `-mini` to sub-command dump of `jmap` tool to skip the content of primitive type arrays in heapdump. See `jmap -help` for more information.

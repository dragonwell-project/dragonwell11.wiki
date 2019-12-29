# 11.0.5.1-preview

## JFR
- Object profiling

## Serviceability
- Added new option `-XX:ArrayAllocationWarningSize=<size>` to print the calling stack of an array allocation whose size beyond the `ArrayAllocationWarningSize`, the default value of this option is `512M`. It can be changed by `jinfo`.
- Added new option `-mini` to sub-command dump of `jmap` tool to skip the content of primitive type arrays in heapdump. See `jmap -help` for more information.

# 11.0.12.8
```
openjdk version "11.0.12.8" 2021-07-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.12.8+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.12.8+0, mixed mode)
```
## GC
- [Issue 133](https://github.com/alibaba/dragonwell11/issues/133): ZGC Monitoring: GarbageCollectorMXBean reports both ZGC cycles and ZGC pauses

# 11.0.11.7

```
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.11+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.11+0, mixed mode)
```

## GC
- [Issue 125](https://github.com/alibaba/dragonwell11/pull/125): ZGC options and ZGC JFR events become production-ready features 
- [Issue 128](https://github.com/alibaba/dragonwell11/pull/128): Fix an assertion failure in ZGC class unloading

### ZGC Options
| Type              | Option                    | Description                                                  |
| ----------------- | ------------------------- | ------------------------------------------------------------ |
| _Memory Uncommit_   | ZUncommit                 | Uncommit unused memory                                       |
|                   | ZUncommitDelay            | Uncommit memory if it has been unused for the specified amount of time (in seconds) |
| _Class Unloading_   | ZUnloadClassesFrequency   | Unload the classes every Nth ZGC cycle. (Set to zero to disable class unloading.) |
| _GC Trigger Timing_ | ZAllocationSpikeTolerance | Allocation spike tolerance factor                            |
|                   | ZCollectionInterval       | Force GC at a fixed time interval (in seconds)               |
|                   | ZProactive                | Enable proactive GC cycles                                   |
|                   | SoftMaxHeapSize           | Soft limit for maximum heap size (manageable option)         |
|                   | ZHighUsagePercent         | Percentage of heap usage for ZGC high usage rule             |
| _Other_             | ZPath                     | Filesystem path for Java heap backing storage                |
|                   | ZFragmentationLimit       | Maximum allowed heap fragmentation                           |
|                   | ZMarkStackSpaceLimit      | Maximum number of bytes allocated for mark stacks            |
|                   | ZRelocationReservePercent | Percentage of total heap size reserved for relocation. (To prevent accidental OOM) |
|                   | ZMediumObjectUpperBound   | Upper bound of the object size in ZGC medium page            |
|                   | ZStatisticsInterval       | Time between statistics print outs (in seconds) (with -XX:+UnlockDiagnosticVMOptions)             |

# 11.0.11.6

```
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.11+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.11+0, mixed mode)
```

## GC
- Backporting production-ready features for ZGC:
  - Redesign C2 load barrier;
  - Class unloading (`ClassUnloading` is available);
  - Uncommit unused memory (`ZUncommit` / `ZUncommitDelay` / `SoftMaxHeapSize`);
  - Huge and tiny heaps (8MB~16TB);
  - Parallel heap pre-touching; 
  - Improved allocation concurrency;
  - JFR events;
- Reserve memory space to avoid OOM (`ZRelocationReservePercent`);
- High usage limitation for heaps (`ZHighUsagePercent`);
- Medium object size limitation (`ZMediumObjectUpperBound`);
- Class unloading frequency (`ZUnloadClassesFrequency`).

## JIT Optimization
- [issue 107](https://github.com/alibaba/dragonwell11/issues/107) Backport: Eliminate continuous uncommon traps in CallSite::init during execution.

## Serialization
- Optimize Java ObjectStream serialization performance. Enabled by `-Dcom.alibaba.enableFastSerialization=true`

# 11.0.10.5
```
openjdk version "11.0.10" 2021-01-19
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.10+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.10+0, mixed mode)
```
## Alpine Linux x86-64 Support
- [Issue 56](https://github.com/alibaba/dragonwell11/issues/56) Backport Portola project. Publish Dragonwell11 JDK which supports Alpine Linux x86-64 platform.

# 11.0.9.4
```
openjdk version "11.0.9" 2020-10-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.9+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.9+0, mixed mode)
```
## Misc
- [Issue 28](https://github.com/alibaba/dragonwell11/issues/28) Using GCC9 to compile Dragonwell11
- [Issue 49](https://github.com/alibaba/dragonwell11/issues/49) Optimizing IdealGraph bit check
## AARCH64 support
- Released aarch64 Dragonwell11
- The released Dragonwell11 binary was built by GCC9.2.0 with -march=armv8.2. **Please use it on an aarch64 server with arm v8.2 support**.
## GC optimizations
- Backport GC working stealing optimizaitons

## Windows supooort
- Released binary with Windows support. But this version is EXPERIMENTAL ONLY. Please do not use it in product environment. 

# 11.0.7.2
```
openjdk version "11.0.7.2" 2020-04-26
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.7.2+9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.7.2+9, mixed mode)
```
## Misc
- [Issue 18](https://github.com/alibaba/dragonwell11/issues/18) Fixed JTreg testing failure caused by JFR object profiling feature
- [Issue 20](https://github.com/alibaba/dragonwell11/issues/20) Upgrade base JDK version to tag `jdk-11.0.7-ga`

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

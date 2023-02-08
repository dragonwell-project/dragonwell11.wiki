# 11.0.18.14
```
openjdk version "11.0.18.14" 2023-01-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.18.14+9-GA (build 11.0.18.14+9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.18.14+9-GA (build 11.0.18.14+9, mixed mode)
```
# features
## Runtime:
1. Wisp: Fix NullPointerException thrown from WispThreadCompositeData.getCompositeData().
2. Wisp: Supports different coroutines waiting on the same socket's read and write events.
3. Add Alibaba Dragonwell vendor specific JDK_TOOLS_OPTIONS: DRAGONWELL_JAVA_TOOL_OPTIONS and DRAGONWELL_JAVA_TOOL_OPTIONS_JDK_ONLY. If set "DRAGONWELL_JAVA_TOOL_OPTIONS_JDK_ONLY" to true, the "DRAGONWELL_JAVA_TOOL_OPTIONS" has no effect on JDK tools like jps,jmap,jstat.
## RISC-V:
1. Release Dragonwell11 RISC-V version.

# Commit logs
|                                            summary                                             |                                cr                                |
|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
|[Misc] Update version                                                                           |[Issue#225]( https://github.com/alibaba/dragonwell11/issues/225)  |
|[Wisp] Separate IO poller                                                                       |[Issue#311]( https://github.com/alibaba/dragonwell8/issues/311)   |
|[Misc] Add vendor specific java tool options: DRAGONWELL_JAVA_TOOL_OPTIONS                      |[Issue#406]( https://github.com/alibaba/dragonwell8/issues/406)   |
|[Misc] add arm64 build and test in workflow                                                     |[Issue#341]( https://github.com/alibaba/dragonwell11/issues/341)  |
|[Wisp] WispThreadCompositeData.getCompositeData() should use legal Thread State String          |[Issue#345]( https://github.com/alibaba/dragonwell11/issues/345)  |
|[Misc] Fix ported TestLibmIntrinsics.java                                                       |[Issue#209]( https://github.com/alibaba/dragonwell11/issues/209)  |
|[Wisp] WispThreadCompositeData.getCompositeData() should handle null WispTask                   |[Issue#345]( https://github.com/alibaba/dragonwell11/issues/345)  |
|[Misc] fix github action and add arm64 build in workflow                                        |[Issue#341]( https://github.com/alibaba/dragonwell11/issues/341)  |
|[RISCV] Backport RVV and support RVV-0.7.1                                                      |[Issue#295]( https://github.com/alibaba/dragonwell11/issues/295)  |
|[RISCV] support paired memory instruction in CSky (#217)                                        |[Issue#217 ]( https://github.com/alibaba/dragonwell11/issues/217 )|
|[Backport] Backport RISC-V backend code from the openjdk/riscv-port repo's initial load         |[Issue#209]( https://github.com/alibaba/dragonwell11/issues/209)  |
|[Misc] fix TestPolicy.java and BuildEEBasicConstraints.java fail because of certificates expired|[Issue#327]( https://github.com/alibaba/dragonwell11/issues/327)  |
|[Misc] fix SpecTest.java intermittently timeout                                                 |[Issue#322]( https://github.com/alibaba/dragonwell11/issues/322)  |
|[Misc] fix testcase bug Test7029048.java                                                        |[Issue#261]( https://github.com/alibaba/dragonwell11/issues/261)  |





# 11.0.17.13
```
openjdk version "11.0.17.13" 2022-10-18
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.17.13+8-GA (build 11.0.17.13+8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.17.13+8-GA (build 11.0.17.13+8, mixed mode)
```
# Feature
## Wisp
- Fix missing oops_do for WispThread
- Blocking io support for SocketChannel and Pipe
- Adapt Thread.stackSize

# Commit logs
|                                         summary                                          |                               cr                               |
|------------------------------------------------------------------------------------------|----------------------------------------------------------------|
|[Misc] Update version                                                                     |[Issue#225]( https://github.com/alibaba/dragonwell11/issues/225)|
|[Misc] fix TestPreemptWisp2InternalBug.java intermittently fail                           |[Issue#313]( https://github.com/alibaba/dragonwell11/issues/313)|
|[Misc] fix port conflict between TestBlockingAccept2.java and TestBlockingAccept2.java    |[Issue#310]( https://github.com/alibaba/dragonwell11/issues/310)|
|[Misc] fix error get PID method in TestMiniHeapDumpOpts.sh and enable it                  |[Issue#308]( https://github.com/alibaba/dragonwell11/issues/308)|
|[Misc] fix TestMiniDump.sh intermittently does not terminate java process when test finish|[Issue#306]( https://github.com/alibaba/dragonwell11/issues/306)|
|[Wisp] Blocking io support for SocketChannel and Pipe                                     |[Issue#272]( https://github.com/alibaba/dragonwell11/issues/272)|
|[Wisp] Adapt `Thread.stackSize`                                                           |[Issue#331]( https://github.com/alibaba/dragonwell11/issues/331)                                                       |
|[Wisp] C1: Clear dead locals for MonitorExit that copies state to generate debuginfo      |[Issue#216]( https://github.com/alibaba/dragonwell8/issues/216) |
|[Misc] fix UnsafeIntrinsicsTest.java run OOM on same machine                              |[Issue#267]( https://github.com/alibaba/dragonwell11/issues/267)|
|[Wisp] Fix missing oops_do for WispThread                                                 |[Issue#263]( https://github.com/alibaba/dragonwell11/issues/263)|




# 11.0.16.12
 ```
openjdk version "11.0.16.12" 2022-07-19
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.16.12+8-GA (build 11.0.16.12+8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.16.12+8-GA (build 11.0.16.12+8, mixed mode)
 ```

# Features

- Enable thread state and ThreadMxbean for wisp threads
- Support ZUnmapBadViews

# Backports
- [8244508: JFR: FlightRecorderOptions reset date format](https://bugs.openjdk.org/browse/JDK-8244508)

# Release Notes


|                                                                   Summary                                                                   |                             Issue                              |
|---------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
|[Misc] Update DRAGONWELL_VERSION to 11.0.16.12.8                                                                                             |[Issue #225](https://github.com/alibaba/dragonwell11/issues/225)|
|[Misc] Decrease the probability of intermittent fail/timeout for wisp/wisp2 testcases; Disable TestSocket.java TestSleep.java by problem list|[Issue #255](https://github.com/alibaba/dragonwell11/issues/255)|
|[Misc] fix testcase bug StepTest.java                                                                                                        |[Issue #252](https://github.com/alibaba/dragonwell11/issues/252)|
|[Backport] 8244508: JFR: FlightRecorderOptions reset date format                                                                             |[Issue #243](https://github.com/alibaba/dragonwell11/issues/243)|
|[GC] Restore option ZUnmapBadViews                                                                                                           |[Pull #240](https://github.com/alibaba/dragonwell11/pull/240)   |
|[Wisp] Support thread state and ThreadMxbean                                                                                                 |[Issue #175](https://github.com/alibaba/dragonwell11/issues/175)|
dragonwell_patches :  6
upstream_patches :  272
malformed_patches :  3
internal_patches :  0

# 11.0.15.11
 ```
openjdk version "11.0.15.11" 2022-04-19
OpenJDK Runtime Environment (Alibaba Dragonwell)-11.0.15.11+9-GA (build 11.0.15.11+9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell)-11.0.15.11+9-GA (build 11.0.15.11+9, mixed mode)
 ```

# Features
### JFR
- Fixed unexpected behavior of ObjectProfiling started via JCMD when sampleobjectallocations is disabled

### GC
- Correct copied bytes calculation for more predicatable gc
- Fixed a C-heap memory leak issue related to OWSTTaskTerminator
- Correctly handle processor id that might be bigger than the number of processors, which caused ZGC to crash

# Release Notes
|                                                                      Summary                                                                      |                                                      Issue                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
|[JFR] Unexpected behavior when enable Opto related allocation event by JCMD when -XX:FlightRecorderOptions=sampleobjectallocations=true is disabled|[Issue #237](https://github.com/alibaba/dragonwell11/issues/237)                                                  |
|[Misc] Fix version number                                                                                                                          |[Issue #225](https://github.com/alibaba/dragonwell11/issues/225)                                                  |
|[GC] 8228609: G1 copy cost prediction uses used vs. actual copied bytes                                                                            |[Issue #226](https://github.com/alibaba/dragonwell11/issues/226)                                                  |
|[GC] Memory leak because OWSTTaskTerminator destructor not called                                                                                  |[Issue #220](https://github.com/alibaba/dragonwell11/issues/220)                                                  |
|[Misc] Fix unstable wisp tests                                                                                                                     |[Issue #192](https://github.com/alibaba/dragonwell11/issues/192)                                                  |
|[GC] 8259765: ZGC: Handle incorrect processor id reported by the operating                                                                         |[Issue #214](https://github.com/alibaba/dragonwell11/pull/214)|
|[Misc] Remove unnecessary tests for Dragonwell11                                                                                                   |[Issue #212](https://github.com/alibaba/dragonwell11/issues/212)                                                  |
|[Misc] Enable action for Dragonwell features                                                                                                       |[Issue #192](https://github.com/alibaba/dragonwell11/issues/192)                                                  |
dragonwell_patches :  8
upstream_patches :  188
malformed_patches :  0
internal_patches :  0

# 11.0.14.10
```
openjdk 11.0.14.10 2022-01-18
OpenJDK Runtime Environment (Alibaba Dragonwell)-11.0.14.10+0-GA (build 11.0.14.10+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell)-11.0.14.10+0-GA (build 11.0.14.10+0, mixed mode)
```

# Release Notes
|                                      Summary                                      |                                                      Issue                                                       |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
|[Misc] Update Dragonwell11 version to 11.0.14.10-GA                                |[Issue #206](https://github.com/alibaba/dragonwell11/issues/206)                                                  |
|[Misc] Update Dragonwell11 version to 11.0.14.10                                   |[Issue #206](https://github.com/alibaba/dragonwell11/issues/206)                                                  |
|[Wisp] Fix TestPassToken                                                           |[Issue #204](https://github.com/alibaba/dragonwell11/issues/204)                                                  |
|[GC] 8233061: ZGC: Enforce memory ordering in segmented bit maps                   |[Issue #194](https://github.com/alibaba/dragonwell11/pull/194)|
|[GC] 8233073: Make BitMap accessors more memory ordering friendly                  |[Issue #194](https://github.com/alibaba/dragonwell11/pull/194)|
|[Misc] fix unstable wisp tests                                                     |[Issue #192](https://github.com/alibaba/dragonwell11/issues/192)                                                  |
|[GC] 8248048: ZGC: AArch64: SIGILL in load barrier register spilling               |[Issue #196](https://github.com/alibaba/dragonwell11/pull/196)|
|[GC] Backport a part of 8257073 for the correctness of accessing a forwarded object|[Issue #195](https://github.com/alibaba/dragonwell11/pull/195)|
|[GC] 8245233: ZGC: Load volatile oops using Atomic::load()                         |[Issue #195](https://github.com/alibaba/dragonwell11/pull/195)|
|[GC] 8254672: ZGC: ZParallelOopsDo/ZSerialWeakOopsDo should use atomic load/store  |[Issue #195](https://github.com/alibaba/dragonwell11/pull/195)|
|[Misc] Update publications in README.md                                            |[Issue #136](https://github.com/alibaba/dragonwell11/issues/136)                                                  |
|[JFR] Fix object profiling stacktrace problem on aarch64 platform                  |[Issue #189](https://github.com/alibaba/dragonwell11/issues/189)                                                  |
dragonwell_patches :  12
upstream_patches :  381
malformed_patches :  0
internal_patches :  0

# 11.0.13.9
 ```
openjdk version "11.0.13.9" 2021-10-19
OpenJDK Runtime Environment (Alibaba Dragonwell)-11.0.13.9+0 (build 11.0.13.9+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell)-11.0.13.9+0 (build 11.0.13.9+0, mixed mode)
 ```
# Release Notes
|                                           Summary                                           |                                                                      Issue                                                                       |
|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
|[JFR] Fix object profiling stacktrace problem on aarch64 platform                            |[Issue #189](https://github.com/alibaba/dragonwell11/issues/189)                                                                                  |
|[Misc] Update Dragonwell11 version to 11.0.13.9                                              |[Issue #183](https://github.com/alibaba/dragonwell11/issues/183)                                                                                  |
|[JFR] Fix JFR related test cases caused by merging 11.0.13                                   |[Issue #188](https://github.com/alibaba/dragonwell11/pull/188)                                |
|[Misc] Add gated checkin github action                                                       |[Issue #187](https://github.com/alibaba/dragonwell11/pull/187)                                                                                                                        |
|[GC] Add test for pause time record of ZGC class unloading                                   |[Issue #181](https://github.com/alibaba/dragonwell11/pull/181)                                |
|[Wisp] Fix Windows and MacOS capability                                                      |[Issue #140](https://github.com/alibaba/dragonwell11/pull/140)                                                                                                                        |
|[GC] MXBean should report the pause time of class unloading                                  |[Issue #180](https://github.com/alibaba/dragonwell11/issues/180)                                                                                  |
|[GC] Disarm all nmethods if the ZGC cycle does not unload classes                            |[Issue #177](https://github.com/alibaba/dragonwell11/issues/177)                                                                                  |
|[GC] 8252500: ZGC on aarch64: Unable to allocate heap for certain Linux kernel configurations|[Issue #173](https://github.com/alibaba/dragonwell11/issues/173)                                                                                  |
|[Backport] 8274329: Fix non-portable HotSpot code in MethodMatcher::parse_method_pattern     |[Issue #70](https://github.com/alibaba/dragonwell11/issues/70)                                                                                    |
|[Misc] Backport 8263185: Mallinfo deprecated in glibc 2.33                                   |[Issue #168](https://github.com/alibaba/dragonwell11/issues/168)                                                                                  |
|[Wisp] Port bug fixes and Multi-tenant support to JDK11                                      |                                                                                                                                                  |
|[Wisp] Port Wisp1/2 to JDK11                                                                 |                                                                                                                                                  |
|[Misc] Update Dragonwell11 version to 11.0.12.8                                              |[Issue #131](https://github.com/alibaba/dragonwell11/issues/131)                                                                                  |
|[GC] 8265136: ZGC: Expose GarbageCollectorMXBeans for both pauses and cycles                 |[Issue #133](https://github.com/alibaba/dragonwell11/issues/133)                                                                                  |
|[GC] 8244291: Test: gc/z/TestGarbageCollectorMXBean.java failed: "unexpected cycles"         |[Issue #133](https://github.com/alibaba/dragonwell11/issues/133)                                                                                  |
|[GC] 8240679: ZGC GarbageCollectorMXBean reports inaccurate post GC heap size for ZHeap pool |[Issue #133](https://github.com/alibaba/dragonwell11/issues/133)                                                                                  |
|[Wisp] Port JKU coroutine support to JDK11                                                   |[Issue #130](https://github.com/alibaba/dragonwell11/issues/130)                                                                                  |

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
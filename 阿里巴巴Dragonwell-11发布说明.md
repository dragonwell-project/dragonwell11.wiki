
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
|[GC] 8233061: ZGC: Enforce memory ordering in segmented bit maps                   |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/194](https://github.com/alibaba/dragonwell11/pull/194)|
|[GC] 8233073: Make BitMap accessors more memory ordering friendly                  |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/194](https://github.com/alibaba/dragonwell11/pull/194)|
|[Misc] fix unstable wisp tests                                                     |[Issue #192](https://github.com/alibaba/dragonwell11/issues/192)                                                  |
|[GC] 8248048: ZGC: AArch64: SIGILL in load barrier register spilling               |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/196](https://github.com/alibaba/dragonwell11/pull/196)|
|[GC] Backport a part of 8257073 for the correctness of accessing a forwarded object|[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/195](https://github.com/alibaba/dragonwell11/pull/195)|
|[GC] 8245233: ZGC: Load volatile oops using Atomic::load()                         |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/195](https://github.com/alibaba/dragonwell11/pull/195)|
|[GC] 8254672: ZGC: ZParallelOopsDo/ZSerialWeakOopsDo should use atomic load/store  |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/195](https://github.com/alibaba/dragonwell11/pull/195)|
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
|[JFR] Fix JFR related test cases caused by merging 11.0.13                                   |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/188](https://github.com/alibaba/dragonwell11/pull/188)                                |
|[Misc] Add gated checkin github action                                                       |[Issue #Issue: #187](#187)                                                                                                                        |
|[GC] Add test for pause time record of ZGC class unloading                                   |[Issue #Issue: https://github.com/alibaba/dragonwell11/pull/181](https://github.com/alibaba/dragonwell11/pull/181)                                |
|[Wisp] Fix Windows and MacOS capability                                                      |[Issue #Issue: #140](#140)                                                                                                                        |
|[GC] MXBean should report the pause time of class unloading                                  |[Issue #180](https://github.com/alibaba/dragonwell11/issues/180)                                                                                  |
|[GC] Disarm all nmethods if the ZGC cycle does not unload classes                            |[Issue #177](https://github.com/alibaba/dragonwell11/issues/177)                                                                                  |
|[GC] 8252500: ZGC on aarch64: Unable to allocate heap for certain Linux kernel configurations|[Issue #173](https://github.com/alibaba/dragonwell11/issues/173)                                                                                  |
|[Backport] 8274329: Fix non-portable HotSpot code in MethodMatcher::parse_method_pattern     |[Issue #70](https://github.com/alibaba/dragonwell11/issues/70)                                                                                    |
|[Misc] Backport 8263185: Mallinfo deprecated in glibc 2.33                                   |[Issue #168](https://github.com/alibaba/dragonwell11/issues/168)                                                                                  |
|[Misc] fix build error in debug mode                                                         |[Issue #Issue: https://aone.alibaba-inc.com/v2/project/355606/task/36295831](https://aone.alibaba-inc.com/v2/project/355606/task/36295831)        |
|[Wisp] fix TestThreadAsWispWhiteList compile error                                           |[Issue #Issue: https://teambition.alibaba-inc.com/task/611e61276d16cd58aab956d0](https://teambition.alibaba-inc.com/task/611e61276d16cd58aab956d0)|
|[Wisp] Fix dead loop when killing threads waiting for objectmonitor                          |[Issue #Issue: https://aone.alibaba-inc.com/v2/project/355606/task/36109495](https://aone.alibaba-inc.com/v2/project/355606/task/36109495)        |
|[Wisp] Thread as Wisp whitelist                                                              |[Issue #Issue: https://teambition.alibaba-inc.com/task/611e61276d16cd58aab956d0](https://teambition.alibaba-inc.com/task/611e61276d16cd58aab956d0)|
|[Wisp] Fix StackOverflow error by setting _stack_overflow_limit in switchTo                  |[Issue #Issue: https://aone.alibaba-inc.com/v2/project/355606/task/36081603](https://aone.alibaba-inc.com/v2/project/355606/task/36081603)        |
|[Wisp] changeset for wispTenant                                                              |[Issue #Issue: https://aone.alibaba-inc.com/task/35465365](https://aone.alibaba-inc.com/task/35465365)                                            |
|[Wisp] Port from jdk8u                                                                       |[Issue #Issue: https://aone.alibaba-inc.com/task/34331904](https://aone.alibaba-inc.com/task/34331904)                                            |
|[Wisp] Socket.getChannel() should return null                                                |[Issue #Issue: https://aone.alibaba-inc.com/v2/project/911459/bug/32794920](https://aone.alibaba-inc.com/v2/project/911459/bug/32794920)          |
|[Wisp] Fix wrong assert                                                                      |[Issue #Issue: https://aone.alibaba-inc.com/v2/project/355606/task/32710331](https://aone.alibaba-inc.com/v2/project/355606/task/32710331)        |
|[Wisp] Dump coroutine classes offsets for CDS by default                                     |[Issue #Issue: https://aone.alibaba-inc.com/task/32545969](https://aone.alibaba-inc.com/task/32545969)                                            |
|[Wisp] Fix Interpreter preempt assertion error                                               |[Issue #Issue: https://aone.alibaba-inc.com/task/29356714](https://aone.alibaba-inc.com/task/29356714)                                            |
|[Wisp] Clear pending exceptions of SOF/OOM when polling happens                              |[Issue #Issue: https://aone.alibaba-inc.com/task/22797161](https://aone.alibaba-inc.com/task/22797161)                                            |
|[Wisp] Get the correct _thread_stat in Coroutine                                             |[Issue #Issue: https://aone.alibaba-inc.com/task/29031438](https://aone.alibaba-inc.com/task/29031438)                                            |
|[Wisp] Fix work-stealing of JFR Event                                                        |[Issue #Issue: https://aone.alibaba-inc.com/task/26743409](https://aone.alibaba-inc.com/task/26743409)                                            |
|[Wisp] Fix deoptimization when monitorexit calls java in synchronized methods or blocks      |[Issue #Issue: https://aone.alibaba-inc.com/req/27285750](https://aone.alibaba-inc.com/req/27285750)                                              |
|[Wisp] AArch64: Fix TestUnsupportedArguments.sh for Wisp                                     |[Issue #Issue: https://work.aone.alibaba-inc.com/issue/27939310](https://work.aone.alibaba-inc.com/issue/27939310)                                |
|[Wisp] Add KillThreads at RCMUnsafe                                                          |[Issue #Issue: https://aone.alibaba-inc.com/task/27828588](https://aone.alibaba-inc.com/task/27828588)                                            |
|[Wisp] Add preempt check in interpreter                                                      |[Issue #Issue: https://aone.alibaba-inc.com/task/27284838](https://aone.alibaba-inc.com/task/27284838)                                            |
|[Wisp] WispControlGroup shutdown support                                                     |[Issue #Issue: https://aone.alibaba-inc.com/task/27273459](https://aone.alibaba-inc.com/task/27273459)                                            |
|[Wisp] Revert back TestWispSocketLeakWhenConnectTimeout.java                                 |[Issue #Issue: https://aone.alibaba-inc.com/task/27728272](https://aone.alibaba-inc.com/task/27728272)                                            |
|[Wisp] Add RCM thread inheritance predicate                                                  |[Issue #Issue: https://aone.alibaba-inc.com/task/27254086](https://aone.alibaba-inc.com/task/27254086)                                            |
|[Wisp] bug fix for class loading with interrupt                                              |[Issue #Issue: https://aone.alibaba-inc.com/task/27201941](https://aone.alibaba-inc.com/task/27201941)                                            |
|[Wisp] Port RCM and wisp patches                                                             |[Issue #Issue: https://aone.alibaba-inc.com/task/26743175](https://aone.alibaba-inc.com/task/26743175)                                            |
|[Wisp] Maintain consistency with AJDK8 for WispCounterMXBean                                 |[Issue #Issue: https://aone.alibaba-inc.com/task/26580591](https://aone.alibaba-inc.com/task/26580591)                                            |
|[Wisp] Support AArch64 platform                                                              |[Issue #Issue: https://aone.alibaba-inc.com/task/25683058](https://aone.alibaba-inc.com/task/25683058)                                            |
|[Wisp] Fix unstable tests                                                                    |[Issue #Issue: https://aone.alibaba-inc.com/task/21519958](https://aone.alibaba-inc.com/task/21519958)                                            |
|[Wisp] Refactor platform related code                                                        |[Issue #Issue: https://aone.alibaba-inc.com/task/25683058](https://aone.alibaba-inc.com/task/25683058)                                            |
|[Wisp] Remove JKU stack trace fp logic                                                       |[Issue #Issue: https://aone.alibaba-inc.com/task/23721353](https://aone.alibaba-inc.com/task/23721353)                                            |
|[Wisp] Port 8.9.14GA patches                                                                 |[Issue #Issue: https://aone.alibaba-inc.com/task/24667955](https://aone.alibaba-inc.com/task/24667955)                                            |
|[Wisp] Compatibility support with CDS                                                        |[Issue #Issue: https://aone.alibaba-inc.com/task/23326020](https://aone.alibaba-inc.com/task/23326020)                                            |
|[Wisp] retire Wisp1                                                                          |[Issue #Issue: https://aone.alibaba-inc.com/task/24108494](https://aone.alibaba-inc.com/task/24108494)                                            |
|[Wisp] ObjectMonitor::wait() checks wrong _pending_exception                                 |[Issue #Issue:]()                                                                                                                                 |
|[Wisp] solve crash for the exit with ThreadAsWisp Task                                       |[Issue #Issue: https://work.aone.alibaba-inc.com/issue/23029296](https://work.aone.alibaba-inc.com/issue/23029296)                                |
|[Wisp] Port 8.8.13fp patches from JDK8                                                       |[Issue #Issue: https://aone.alibaba-inc.com/task/22953956](https://aone.alibaba-inc.com/task/22953956)                                            |
|[Wisp] solve crash with TestPreemptWispInternalBug in slowdebug                              |[Issue #Issue: https://aone.alibaba-inc.com/task/22820956](https://aone.alibaba-inc.com/task/22820956)                                            |
|[Wisp] solve port issue from JDK8                                                            |[Issue #Issue: https://aone.alibaba-inc.com/task/22795753](https://aone.alibaba-inc.com/task/22795753)                                            |
|[Wisp] Fix findclass error in throwing shutdown exception                                    |[Issue #Issue:https://aone.alibaba-inc.com/task/22795900](https://aone.alibaba-inc.com/task/22795900)                                             |
|[Wisp] port wisp2 shutdown fix to JDK11                                                      |[Issue #Issue: https://aone.alibaba-inc.com/task/22787660](https://aone.alibaba-inc.com/task/22787660)                                            |
|[Wisp] unify the naming rule for Wisp cases in JDK11                                         |[Issue #Issue: https://aone.alibaba-inc.com/task/22777128](https://aone.alibaba-inc.com/task/22777128)                                            |
|[Wisp] Port WispCounterMXBean and PerfCounterMonitor to JDK11                                |[Issue #Issue: https://aone.alibaba-inc.com/task/21437010](https://aone.alibaba-inc.com/task/21437010)                                            |
|[Wisp] sync with ajdk 8.8.13                                                                 |[Issue #Issue: https://aone.alibaba-inc.com/task/22756678](https://aone.alibaba-inc.com/task/22756678)                                            |
|[Wisp11] solve slowdebug issue for the previous checkin                                      |[Issue #Issue: https://aone.alibaba-inc.com/task/22755676](https://aone.alibaba-inc.com/task/22755676)                                            |
|[Wisp] Port jstack related changes to JDK11                                                  |[Issue #Issue: https://aone.alibaba-inc.com/task/22742140](https://aone.alibaba-inc.com/task/22742140)                                            |
|[Wisp] Remove useless list of coroutine_stack and coroutine_stack_cache (port to jdk11)      |[Issue #Issue: https://aone.alibaba-inc.com/task/21519209](https://aone.alibaba-inc.com/task/21519209)                                            |
|[Wisp] fix jdk11 module name errors for WispStealCandidates                                  |[Issue #Issue: https://aone.alibaba-inc.com/task/22075951](https://aone.alibaba-inc.com/task/22075951)                                            |
|[Wisp11] Port 8.7.12_GA changes to JDK11                                                     |[Issue #Issue: https://aone.alibaba-inc.com/task/22102791](https://aone.alibaba-inc.com/task/22102791)                                            |
|[Wisp] add JDK11 @ReservedStackAccess annotation support                                     |[Issue #Issue: https://aone.alibaba-inc.com/task/19868827](https://aone.alibaba-inc.com/task/19868827)                                            |
|[Wisp] Port change to solve assert failures with slow-debug build                            |[Issue #Issue: https://aone.alibaba-inc.com/task/21343603](https://aone.alibaba-inc.com/task/21343603)                                            |
|[Wisp] fix jvm crash when debugging coroutine switchTo problem                               |[Issue #Issue: https://aone.alibaba-inc.com/task/19922832?from=ak&from=ak&](https://aone.alibaba-inc.com/task/19922832?from=ak&from=ak&)          |
|[Wisp] solve assertion failure related to BarrierSet                                         |[Issue #Issue: https://aone.alibaba-inc.com/task/21343603](https://aone.alibaba-inc.com/task/21343603)                                            |
|[Wisp] modify cases to solve JDK11 failure                                                   |[Issue #Issue: https://aone.alibaba-inc.com/task/21402424](https://aone.alibaba-inc.com/task/21402424)                                            |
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
- [Issue 133](https://github.com/alibaba/dragonwell11/issues/133): ZGC监控：GarbageCollectorMXBean分别报告ZGC周期和ZGC暂停

# 11.0.11.7

```
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.11+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.11+0, mixed mode)
```

## GC
- [Issue 125](https://github.com/alibaba/dragonwell11/pull/125): ZGC选项和ZGC的JFR事件成为生产就绪的特性 
- [Issue 128](https://github.com/alibaba/dragonwell11/pull/128): 修复ZGC类卸载的assertion错误

ZGC选项
| Type       | Option                    | Description                                         |
| ---------- | ------------------------- | --------------------------------------------------- |
| *内存归还* | ZUncommit                 | 归还无用内存                                        |
|            | ZUncommitDelay            | 归还一段时间未使用的内存（单位：秒）                |
| *类卸载*   | ZUnloadClassesFrequency   | 每N个ZGC周期执行一次类卸载（设置为0则不执行类卸载） |
| *GC触发时机* | ZAllocationSpikeTolerance | 分配毛刺容忍比率（数值越大，触发时机越早）          |
|            | ZCollectionInterval       | 固定时间触发一次GC（单位：秒）                      |
|            | ZProactive                | 主动触发GC                                          |
|            | SoftMaxHeapSize           | 最大堆容量的软限制 (manageable选项)                 |
|            | ZHighUsagePercent         | 超过高水位百分比则触发GC                            |
| *其他*      | ZPath                     | 支持Java堆的临时文件的路径                          |
|            | ZFragmentationLimit       | 最大允许的垃圾占比                                  |
|            | ZMarkStackSpaceLimit      | 标记站对最大空间                                    |
|            | ZRelocationReservePercent | 预留给转移对象的堆空间比例  (防止意外的OOM)         |
|            | ZMediumObjectUpperBound   | ZGC中等页面内的对象大小上限                         |
|            | ZStatisticsInterval       | ZGC统计信息输出间隔时间（需打开UnlockDiagnosticVMOptions）              |



# 11.0.11.6

```
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.11+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.11+0, mixed mode)
```

## ZGC生产就绪
- ZGC代码移植:
  - C2读屏障重构;
  - 类卸载 (`ClassUnloading`可用);
  - 归还无用内存 (`ZUncommit` / `ZUncommitDelay` / `SoftMaxHeapSize`);
  - 支持16TB大堆与8MB小堆;
  - Pre-touch并行化; 
  - 提高分配并发度;
  - JFR事件;
- 预留空间：避免并发转移引发的OOM (`ZRelocationReservePercent`);
- 堆的高水位限制 (`ZHighUsagePercent`);
- 中等对象上限 (`ZMediumObjectUpperBound`);
- 类卸载频率 (`ZUnloadClassesFrequency`).

## JIT优化
- C2: 消除在CallSite::init中连续发生的uncommon traps.

## 序列化优化
- 优化Java ObjectStream序列化，通过`-Dcom.alibaba.enableFastSerialization=true`开启

# 11.0.10.5
```
openjdk version "11.0.10" 2021-01-19
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.10+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.10+0, mixed mode)
```
## Alpine Linux x86-64平台支持
- [Issue 56](https://github.com/alibaba/dragonwell11/issues/56) Backport Portola项目，发布了支持Alpine Linux x86-64平台的Dragonwell11版本

# 11.0.9.4
```
openjdk version "11.0.9" 2020-10-20
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.9+0)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.9+0, mixed mode)
```
## Misc
- [Issue 28](https://github.com/alibaba/dragonwell11/issues/28) 使用GCC9编译Dragonwell11以提升性能
- [Issue 49](https://github.com/alibaba/dragonwell11/issues/49) 优化条件跳转指令生成
## AARCH64支持
- 发布了支持aarch64的Dragonwell11
- 发布的aarch64版Dragonwell11使用gcc9.2.0编译，并添加了-march=armv8.2。**请在支持ARMv8.2指令集的机器上运行**
## GC优化
- Backport GC working stealing相关优化
## Windows Experimental 版本发布
- 不支持Drgonwell特有功能(Wisp,JWarmup,Elastic-heap,Multi-tenant), 未经过生产验证


# 11.0.7.2
```
openjdk version "11.0.7.2" 2020-04-26
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.7.2+9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.7.2+9, mixed mode)
```
## Misc
- [Issue 18](https://github.com/alibaba/dragonwell11/issues/18) 修复了JFR object profiling特性造成的JTreg测试失败
- [Issue 20](https://github.com/alibaba/dragonwell11/issues/20) 升级基础JDK版本到OpenJDK11u版本`jdk-11.0.7-ga`

# 11.0.5.1-preview
```
openjdk version "11.0.5.1-preview" 2019-12-29
OpenJDK Runtime Environment (Alibaba Dragonwell) (build 11.0.5.1-preview+7)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell) (build 11.0.5.1-preview+7, mixed mode)
```
## 特性
### JFR 
- 增加 Object Profiling 的支持，使用`-XX:FlightRecorderOptions=sampleobjectallocations=true`开启这个功能。在当前版本中，这个特性会对C2分配的新对象（实例或者数组）进行采样，在命中采样间隔时会发送相应的 JFR 事件（OptoInstanceObjectAllocation/OptoArrayObjectAllocation）对命中的新对象分配进行追踪。用户可以使用 JMC 分析对象创建的热点路径。更多的细节请参考用户指南。

### Serviceability支持
- jmap的dump子命令支持“mini”选项，可以在做heapdump时忽略掉原始类型数组的内容，详情请参考jmap工具的帮助信息。
- 增加了参数ArrayAllocationWarningSize，默认值为512M。当分配的对象大小超过该值的时候，标准输出里会显示分配的堆栈。该参数可以通过jinfo动态修改

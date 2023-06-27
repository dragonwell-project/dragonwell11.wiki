# 11.0.19.15
```
openjdk version "11.0.19.15" 2023-04-18
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.19.15+7-GA (build 11.0.19.15+7)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.19.15+7-GA (build 11.0.19.15+7, mixed mode)
```
# Feature
## VectorAPI Backport
1. 提供了1st incubator VectorAPI。JDK用户可以通过VectorAPI来使用向量化运算来提升性能。
这些API在运行时能够可靠地编译为当前支持的CPU架构上的最佳向量化指令，从而获得优于同等标量计算的性能。
2. 支持平台：x86
3. 修复了1st incubator相关的一系列bugs
4. 相关的代码提交：
- JDK-8265317: [vector] assert(payload->is_object()) failed: expected 'object' value for scalar-replaced boxed vector but got: NULL
- JDK-8263125: During deoptimization vectors should reassign scalarized payload after all objects are reallocated.
- JDK-8262096: Vector API fails to work due to VectorShape initialization exception
- JDK-8257625: C2: Harden input checks in vector intrinsics
- JDK-8265956: JVM crashes when matching LShiftVB Node
- JDK-8255915: jdk/incubator/vector/AddTest.java timed out
- JDK-8263972: C2: LoadVector/StoreVector type mismatch in MemNode::can_see_stored_value()
- JDK-8259775: [Vector API] Incorrect code-gen for VectorReinterpret operation
- JDK-8258272: LoadVectorMaskedNode can't be replaced by zero con
- JDK-8259213: Vector conversion with part > 0 is not getting intrinsic implementation
- JDK-8257537: [vector] Cleanup redundant bitwise cases on floating point vectors
- JDK-8257165: C2: Improve box elimination for vector masks and shuffles
- JDK-8259353: VectorReinterpretNode is incorrectly optimized out
- JDK-8258989: JVM is failed to inline in jdk.internal.vm.vector.VectorSupport::convert
- JDK-8257806: Optimize x86 allTrue and anyTrue vector mask operations of Vector API
- JDK-8255959: Timeouts in VectorConversion tests
- JDK-8257057: C2: Improve safepoint processing during vector scalarization pass
- JDK-8256585: Remove in-place conversion vector operators from Vector API
- JDK-8256995: [vector] Improve broadcast operations
- JDK-8256073: Improve vector rematerialization support
- JDK-8255367: C2: Deoptimization during vector box construction is broken
- JDK-8256058: Improve vector register handling in RegisterMap::pd_location() on x86
- JDK-8256581: Refactor vector conversion tests
- JDK-8255448: Fastdebug JVM crashes with Vector API when PrintAssembly is turned on
- JDK-8256054: C2: Floating-point min/max operations on vectors intermittently produce wrong results for NaN values
- JDK-8255565 [Vector API] Add missing format strings for extract instructs in x86.ad
- JDK-8255438 [Vector API] More instructs in x86.ad should use legacy mode for code-gen
- JDK-8255349: Vector API issues on Big Endian
- JDK-8255378 [Vector API] Remove redundant vector length check after JDK-8254814 and JDK-8255210
- JDK-8255210 [Vector API] jdk/incubator/vector/Int256VectorTests.java crashes on AVX512 machines
- JDK-8255174: Vector API unit tests for missed public api code coverage
- JDK-8255022: Documentation missing for Vector API zero methods
- JDK-8255020: Minor updates to docs jdk.incubator.vector
- JDK-8244186: assertion failure test/jdk/javax/net/ssl/DTLS/RespondToRetransmit.java
- JDK-8242491: C2: assert(v2->bottom_type() == vt) failed: mismatch when creating MacroLogicV
- JDK-8250745: assert(eval_map.contains(n)) failed: absent
- JDK-8223347: Integration of Vector API (Incubator)
- JDK-8239009: C2: Don't use PSHUF to load scalars from memory on x86
- JDK-8242492: C2: Remove Matcher::vector_shift_count_ideal_reg()
- JDK-8241434: x86: Fix Assembler::emit_operand asserts for XMM registers
- JDK-8242070: AArch64: Fix a typo introduced by JDK-8238690
- JDK-8238690: C2: Handle vector shifts by constant and non-constant scalar uniformly
- JDK-8242073: x86_32 build failure after JDK-8241040
- JDK-8241040: Support for AVX-512 Ternary Logic Instruction.
- JDK-8239008: C2: Simplify Replicate support for sub-word types on x86
- JDK-8238680: C2: Remove redundant AD instructions for Replicate nodes
- Subset of 8223320 for VectorAPI: 8223347
- JDK-8241042: x86_64: Improve Assembler generation.
- JDK-8234891: AArch64: Fix build failure after JDK-8234387
- JDK-8240248: Extend superword reduction optimizations for x86
- JDK-8236443: Issues with specializing vector register type for phi operand with generic operands
- JDK-8236364: TEMP vector registers could be incorrectly assigned upper bank xmm registers after Generic Operands (JDK-8234391)
- JDK-8235756: C2: Merge AD instructions for DivV, SqrtV, and FmaV nodes
- JDK-8235825: C2: Merge AD instructions for Replicate nodes
- JDK-8235688: C2: Merge AD instructions for AddV, SubV, and MulV nodes
- JDK-8235719: C2: Merge AD instructions for ShiftV, AbsV, and NegV nodes
- JDK-8235824: C2: Merge AD instructions for AddReductionV and MulReductionV nodes
- JDK-8235405: C2: Merge AD instructions for different vector operations
- JDK-8234391: C2: Generic vector operands
- JDK-8234392 C2: Extend Matcher::match_rule_supported_vector() with element type information
- JDK-8234394: C2: Dynamic register class support in ADLC
- JDK-8234387: C2: Better support of operands with multiple match rules in AD files
## CDS Backport
1. JDK-8286277: 修复在使用CDS的情况下，对class进行Verify的bug。此bug会导致okhttp的包如果在CDS中使用时会出现类校验失败的问题
2. 提供了 EagerAppCDS 和 QuickStart 特性，用户可以执行两次 `-Xquickstart:verbose` 进行开启：第一次用于 trace 内部数据、dump 共享文件，第二次用于 replay 加速应用启动。
## Async Log Backport
1. JDK-8255756: 修改并简化关闭日志操作，disable_outputs在后续测试中会出现crash，所以需要移植。
2. JDK-8256178: 给LogFileStreamOutput::write()中用到的锁添加RAII机制，和上游保持一致。
3. JDK-8256008: 磁盘写失败时增加报错。
4. JDK-8266536: 增加一个重载函数os::iso8601_time()，可以输出特定时间，为异步日志提供便利。
5. JDK-8266503: 修改Decorations类使其可以安全地被复制，并减小其大小，在后续patch JDK-8267952中会用到。
6. JDK-8229517: 初步支持异步日志功能。
7. JDK-8267926: 修复debug模式下LogDecorations和LogOutput::_decorators不一致的问题。
8. JDK-8268165: 修复rotate()失败导致的crash问题，增加对_stream是否为空的检测。
9. JDK-8268852: 由于AsyncLogWriter是一种特殊的gc线程，所以不应该覆盖is_Named_thread()。
10. JDK-8268638: 修复JVM退出时信号量损坏问题。
11. JDK-8269064: 修复丢失信息时导致的内存泄漏问题。
12. JDK-8267952: 增加对动态改变tag和decorator的支持。
13. JDK-8269865: 处理信号量溢出问题。
14. JDK-8273610: 修复LogTestFixture::restore_config()中对options的修改。
15. JDK-8267517: 为stdout和stderr增加async log功能。
16. JDK-8288904: 修复内存顺序问题，防止对LogOutputList节点的修改在检查reader前面。
17. JDK-8305819: 修复LogOutputList并发读写时乱序导致的错误，在读写两侧增加内存屏障。
## Quickstart
目前QuickStart框架已经支持Alibaba Dragonwell Extended Edition 11.0.19.15 (以及之后的版本)。
1. 增加了自动触发dump的功能，此功能是为了配合k8s中环境中使用快速启动，不建议直接使用此功能。
2. 为AArch64平台增加CDS支持
### QuickStart 框架介绍
#### 描述
使用 `-Xquickstart` 参数 run 两次应用，第二次 run 时，根据第一次 run 时的数据，应用可以得到启动性能提升。
#### 集成特性
下表中的特性都可以通过QuickStart框架使用。

|  | 描述 | 约束 |
| --- | --- | --- |
| AppCDS | AppCDS全称为Application Class Data Sharing。第一次使用时，虚拟机把用户使用的 classes dump 到文件中去。后续的进程则可以直接使用该文件加速类加载流程，从而达到启动加速的效果。 | 1、不支持自定义class loader |
| **EagerAppCDS** | **AppCDS 的激进版本，阿里 JVM 团队研发，效果会较大程度上优于 AppCDS。** | **用户需要自行保证class与加速文件一致性，即class变化，每次发布时cache都需要重新生成。** |

#### 流程与基本原理
应用进程需要至少 run 两次，来达到最优的启动效果。

|  | 该 java 进程的角色 | 描述 |
| --- | --- | --- |
| 第一次启动应用 | `Tracer` | 
- 默认在此进程退出时 dump 出共享的缓存文件
- 或者，用户也可以手动使用 `jcmd <pid> QuickStart.dump` 命令在进程启动完成后的任意时间 dump 出共享的缓存文件。
 |
  | 第二次及更多次启动应用 | `Replayer` | 
- 第二次或更多次 run 应用时，应用的 java 进程是一个 `Replayer` 角色
- 读取 `Tracer` 进程 dump 出来的用于启动加速的共享缓存文件进而执行优化，获得性能收益
 |

### QuickStart 使用说明
#### 快速上手
通过增加`-Xquickstart`参数体验QuickStart的加速启动效果。
```git
# Trace阶段： 第一次运行生成dump文件，用于后续加速启动（也可以直接运行java类而非jar包）
<Alibaba-Dragonwell11>/bin/java -Xquickstart:verbose -jar <jar-name>
# Replay阶段： 此后（第二次以及之后）运行使用dump文件，达成快速启动
<Alibaba-Dragonwell11>/bin/java -Xquickstart:verbose -jar <jar-name>
```
#### 参数说明
**使用QUI查看start框架的java参数的格式是：-Xquickstart[:option,...]，用户可以通过**`**-Xquickstart:help**`**查看细节说明**
##### mode
设置当前QuickStart的运行模式

|  | 作用 | 示例/额外说明 |
| --- | --- | --- |
| help | 打印 QuickStart 使用说明和帮助。 | `-Xquickstart:help`  |
| destroy | 删除 QuickStart 指定的共享目录，不保证正在使用共享文件的 java 进程不受影响。
删除后会直接退出进程。 | `-Xquickstart:destory` |
| printStat | 打印当前缓存内容 | `-Xquickstart:printStat` |
| profile | 只记录profile信息不触发dump。这意味着本次运行仅收集程序运行的类的基本信息并保存到cache中。（只是第一次运行程序的一部分，需要和dump结合使用，才能完整生成加速文件。） | `-Xquickstart:profile`  |
| dump | 根据cache目录中的profile进行dump。这意味着本次运行利用之前profile产生的cache中的文件生成加速文件（是第一次运行程序的另一部分，此前必须运行过profile） | `-Xquickstart:dump`  |
| （空白） | 如果不加任何mode，虚拟机会自动帮助用户判断是第几次运行——如果没有缓存，则这一次会进行trace（profile+dump），如果已经有缓存，则这一次会直接replay。 | `-Xquickstart` |
| verbose | 打印 QuickStart 框架的输出日志。 | `-Xquickstart:verbose` |

##### settings
设置额外信息

|  | 作用 | 示例/额外说明 |
| --- | --- | --- |
| verbose | 打印 QuickStart 框架的输出日志。 | `-Xquickstart:verbose` |
| path=<path> | 规定快速启动的缓存位置，如果没有，则使用默认路径`/<your-home-dir>/alibaba.quickstart.sharedcache/`
- 用户可以使用 `-Xquickstart:path=xxx` 或 `export QUICKSTART_CACHE_PATH=xxx` 来指定 path 的地址为 `xxx`
 | 按 `1` `2` `3` 的优先级处理：
1. `-Xquickstart:path=<path>` 

或者指定环境变量
2. `QUICKSTART_CACHE_PATH=<path>`
3. 如果 1 2 都没指定，默认目录是用户目录 

`~/alibaba.quickstart.sharedcache/`
没有会自动创建。 |
| containerImageEnv=<env> | 执行获取容器镜像的环境变量，这里的<env>环境变量应该是容器的唯一ID。 | `-Xquickstart:containerImageEnv=<env>` |

#### optimizations & opt
设置定制化的启动加速需要

|  | 作用 | 示例/额外说明 |
| --- | --- | --- |
| appcds | 用 `+/-` 开启/关闭 appcds 和 eagerappcds 特性 | `-Xquickstart:verbose,+appcds` |
| eagerappcds | 用 `+/-` 开启/关闭 eagerappcds 特性
- 关闭后，默认使用官方App CDS特性
 | `-Xquickstart:verbose,+eagerappcds` |

#### 额外配置
**EagerAppCDS支持自定义Classloader。**
EagerAppCDS本身配置了一些常用的ClassLoader，但是如果用户自定义ClassLoader，则需要通过配置告诉JVM如何唯一来标识这个ClassLoader，你可以基于JVM自带的ClassLoader进行修改，修改以后通过参数:
`-Dcom.alibaba.util.xmlconfig=/path/to/classloader-config.xml`。配置文件会基于最新的配置文件进行增量的修改。
原有的配置文件：[https://github.com/dragonwell-project/serverless-adapter/blob/main/src/main/resources/classloader-config.xml](https://github.com/dragonwell-project/serverless-adapter/blob/main/src/main/resources/classloader-config.xml)
### 补充说明
#### 工具补充

1. 我们提供了 **jcmd **的相关命令以供用户手动dump：
- 使用 `jcmd <pid> QuickStart.dump` 命令来非交互式做 dump，只会生效一次。（如果不使用 jcmd，那么默认会在用户进程退出时做dump）
2. 我们提供了 **环境变量 **来自动触发QuickStart
- 在进程内读取 `ALIBABA_QUICKSTART_ROLE` 这个环境变量：
   - a. 如果没检索到此变量，说明 quickstart 没生效
   - b. 如果检查到 `TRACER`/`REPLAYER`/`NORMAL` 这些字符串，都说明 quickstart 生效了。其中 
      - I. `TRACER` 说明 quickstart 在 trace 的步骤中；
      - II. `REPLAYER` 说明 quickstart 在 replay 的过程中；
      - III. 如果是 `NORMAL` 说明当前在 quickstart 的一个特殊中间流程中，可以不用特殊处理。
#### 报错处理
| 报错名称 | 错误描述 | 原因 | 解决 |
| --- | --- | --- | --- |
| Fail to create LOCK file | Trace/Profile阶段：正常运行但不做Trace或者Profile | 前一个进程或者多个进程同时在一个目录中进行Trace或者Profile | 如果其它进程Trace或者Dump失败了，可以通过-Xquickstar:destory删除掉；如果是多个进程，确保path参数不冲突 |
| Error: non-empty directory '%s' | Dump阶段：Dump失败 | AppCDS默认不支持dump class文件夹中的class,默认不支持原因是由于class无法快速校验是否发生变化。 | 如果应用自己能确保class与jsa的一致性，可以通过选项-XX:+IgnoreAppCDSDirCheck开启 |
| metadata file may be destroyed by another process | replay阶段：继续运行但不加速 | cache目录中缺少文件metadata。
cache可能不是一个合法的目录或者metadata被误删除了 | 重新Trace确保cache目录中的文件完整 |
| VM Version isn't the same | replay阶段：继续运行但不加速 | Trace阶段的JDK与Replay的JDK版本不一致，由于版本不一致，可能Java Archive文件在二进制上不兼容会有crash风险 | 确保Trace和Replay的JDK版本一致性 |
| An error has occurred while processing the shared archive file.
A jar file is not the one used while building the shared archive file | replay阶段：终止进程 | Trace和Replay时classpath中的jar包文件的修改时间或者大小不一致。 | 确保文件的修改时间和大小与Trace时完全一致。 |
| Required classpath entry does not exist | replay阶段：终止进程 | Trace和Replay时的classpath发生变化。 | 确保classpath完全一致。 |

## 快速启动效果的影响因素
### 应用在启动过程中加载类的数量
CDS加速的是Class加载的性能，如果启动过程中加载的类数量不多，那么可能效果不明显。
如果要确认启动过程中类的数量，可以通过增加选项`-verbose:class`或者`jcmd <PID> PerfCounter.print`查看。
### 应用在启动过程中是否符合快速启动的限制条件
只有符合一定条件的类才能被加速，如下是常见的原因导致无法加速：

| 原因 | 如何确认 | 如何规避? |
| --- | --- | --- |
| 类校验失败 | 检查生成cache的目录下logs/jsa.log搜索关键词Preload Warning: | 这些类可能是一些比较老的JDK编译的类，可以考虑更新到比较新的版本 |
| JavaAgent对类做了redefine或者transform | javaagent可以通过命令行参数或者动态的attach。
命令行参数检查是否有-javaagent
动态attach可以检查一下是否运行有其它java进程 | 无法规避。由于transform实际上修改了Class,会导致Class以及相关的子类都会失效，可能会影响大量的类无法加速。
可以通过尽量减少不必要的transform来缓解 |
| jar的文件大小或者时间发生了变化 | 检查日志中quickstart是否有相关的warning或者error | 要确保jar大小以及修改时间与dump时的一致性 |
| 业务应用的 ClassLoader 没有被注册在 EagerAppCDS 的配置文件中（我们已经生成了规则自动注册了包括 tomcat 的`WebappClassLoader`、springboot 的 `LaunchedURLClassLoader`等等。但是业务应用完全可以自定义自己的 classloaders。这样这些不在白名单的 loaders 不会被 EagerAppCDS 识别。 | 业务应用自身熟悉自己定义的 classloader 的话，可以识别出来；以及如果非以上原因的情况下加速效果不好的话，可以考虑这点。 | 
1. 可以通过`com.alibaba.util.Utils.registerClassLoader(ClassLoader loader, String name)`这个 API 给自定义的某个 classloader **对象（注意是对象级别）**注册一个独一无二的自定义名称，这样 EagerAppCDS 就可以识别这个我们自定义的 classloader。
2. 写一个 xml 的配置文件来让EagerAppCDS 自动识别。这种方法可以避免侵入业务代码。
 |

## GC Backport
1. JDK-8297247: 加入G1的Remark和Cleanup阶段的GarbageCollectorMXBean

## 其他
- 增加海光平台支持

# 提交记录
|                                                                    summary                                                                     |                                    cr                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                                                                                           |[Issue#225]( https://github.com/dragonwell-project/dragonwell11/issues/225)|
|[Backport] 8305819: LogConfigurationTest intermittently fails on AArch64                                                                        |[Issue#529]( https://github.com/dragonwell-project/dragonwell11/issues/529)|
|[Backport] 8288904: Incorrect memory ordering in UL                                                                                             |[Issue#529]( https://github.com/dragonwell-project/dragonwell11/issues/529)|
|[EagerAppCDS] Add CDS Support for AArch64                                                                                                       |[Issue#547]( https://github.com/dragonwell-project/dragonwell11/issues/547)|
|[Backport] 8297247: Add GarbageCollectorMXBean for Remark and Cleanup                                                                           |[Issue#538]( https://github.com/dragonwell-project/dragonwell11/issues/538)|
|[Backport] 8262096: Vector API fails to work due to VectorShape initialization exception                                                        |[Issue#543]( https://github.com/alibaba/dragonwell11/issues/543)           |
|[Misc] Add riscv build in workflow                                                                                                              |[Issue#540]( https://github.com/dragonwell-project/dragonwell11/issues/540)|
|[Misc] RISC-V backend build broken after merging VectorAPI                                                                                      |[Issue#510]( https://github.com/dragonwell-project/issues/510)             |
|[Backport] JDK-8286277: CDS VerifyError when calling clone() on object array                                                                    |[Issue#536]( https://github.com/dragonwell-project/dragonwell11/issues/536)|
|[Backport] 8265317: [vector] assert(payload->is_object()) failed: expected 'object' value for scalar-replaced boxed vector but got: NULL        |[Issue#507]( https://github.com/alibaba/dragonwell11/issues/507)           |
|[Backport] 8263125: During deoptimization vectors should reassign scalarized payload after all objects are reallocated.                         |[Issue#465]( https://github.com/alibaba/dragonwell11/issues/465)           |
|[Backport] 8257625: C2: Harden input checks in vector intrinsics                                                                                |[Issue#453]( https://github.com/alibaba/dragonwell11/issues/453)           |
|[Backport] 8265956: JVM crashes when matching LShiftVB Node                                                                                     |[Issue#464]( https://github.com/alibaba/dragonwell11/issues/464)           |
|[Backport] 8255915: jdk/incubator/vector/AddTest.java timed out                                                                                 |[Issue#467]( https://github.com/alibaba/dragonwell11/issues/467)           |
|[Backport] 8263972: C2: LoadVector/StoreVector type mismatch in MemNode::can_see_stored_value()                                                 |[Issue#466]( https://github.com/alibaba/dragonwell11/issues/466)           |
|[Backport] 8259775: [Vector API] Incorrect code-gen for VectorReinterpret operation                                                             |[Issue#462]( https://github.com/alibaba/dragonwell11/issues/462)           |
|[Backport] 8258272: LoadVectorMaskedNode can't be replaced by zero con                                                                          |[Issue#461]( https://github.com/alibaba/dragonwell11/issues/461)           |
|[Backport] 8259213: Vector conversion with part > 0 is not getting intrinsic implementation                                                     |[Issue#458]( https://github.com/alibaba/dragonwell11/issues/458)           |
|[Backport] 8257537: [vector] Cleanup redundant bitwise cases on floating point vectors                                                          |[Issue#452]( https://github.com/alibaba/dragonwell11/issues/452)           |
|[Backport] 8257165: C2: Improve box elimination for vector masks and shuffles                                                                   |[Issue#450]( https://github.com/alibaba/dragonwell11/issues/450)           |
|[Backport] 8259353: VectorReinterpretNode is incorrectly optimized out                                                                          |[Issue#460]( https://github.com/alibaba/dragonwell11/issues/460)           |
|[Backport] 8258989: JVM is failed to inline in jdk.internal.vm.vector.VectorSupport::convert                                                    |[Issue#459]( https://github.com/alibaba/dragonwell11/issues/459)           |
|[Backport] 8257806: Optimize x86 allTrue and anyTrue vector mask operations of Vector API                                                       |[Issue#455]( https://github.com/alibaba/dragonwell11/issues/455)           |
|[Backport] 8255959: Timeouts in VectorConversion tests                                                                                          |[Issue#454]( https://github.com/alibaba/dragonwell11/issues/454)           |
|[Backport] 8257057: C2: Improve safepoint processing during vector scalarization pass                                                           |[Issue#449]( https://github.com/alibaba/dragonwell11/issues/449)           |
|[Backport] 8256585: Remove in-place conversion vector operators from Vector API                                                                 |[Issue#448]( https://github.com/alibaba/dragonwell11/issues/448)           |
|[Backport] 8256995: [vector] Improve broadcast operations                                                                                       |[Issue#451]( https://github.com/alibaba/dragonwell11/issues/451)           |
|[Backport] 8256073: Improve vector rematerialization support                                                                                    |[Issue#447]( https://github.com/alibaba/dragonwell11/issues/447)           |
|[Backport] 8255367: C2: Deoptimization during vector box construction is broken                                                                 |[Issue#446]( https://github.com/alibaba/dragonwell11/issues/446)           |
|[Backport] 8256058: Improve vector register handling in RegisterMap::pd_location() on x86                                                       |[Issue#444]( https://github.com/alibaba/dragonwell11/issues/444)           |
|[Backport] 8256581: Refactor vector conversion tests                                                                                            |[Issue#443]( https://github.com/alibaba/dragonwell11/issues/443)           |
|[Backport] 8255448: Fastdebug JVM crashes with Vector API when PrintAssembly is turned on                                                       |[Issue#442]( https://github.com/alibaba/dragonwell11/issues/442)           |
|[Backport] 8256054: C2: Floating-point min/max operations on vectors intermittently produce wrong results for NaN values                        |[Issue#439]( https://github.com/alibaba/dragonwell11/issues/439)           |
|[Backport] 8255565 [Vector API] Add missing format strings for extract instructs in x86.ad                                                      |[Issue#438]( https://github.com/alibaba/dragonwell11/issues/438)           |
|[Backport] 8255438 [Vector API] More instructs in x86.ad should use legacy mode for code-gen                                                    |[Issue#437]( https://github.com/alibaba/dragonwell11/issues/437)           |
|[Backport] 8255349: Vector API issues on Big Endian                                                                                             |[Issue#435]( https://github.com/alibaba/dragonwell11/issues/435)           |
|[Backport] 8255378 [Vector API] Remove redundant vector length check after JDK-8254814 and JDK-8255210                                          |[Issue#436]( https://github.com/alibaba/dragonwell11/issues/436)           |
|[Backport] 8255210 [Vector API] jdk/incubator/vector/Int256VectorTests.java crashes on AVX512 machines                                          |[Issue#434]( https://github.com/alibaba/dragonwell11/issues/434)           |
|[Backport] 8255174: Vector API unit tests for missed public api code coverage                                                                   |[Issue#433]( https://github.com/alibaba/dragonwell11/issues/433)           |
|[Backport] 8255022: Documentation missing for Vector API zero methods                                                                           |[Issue#432]( https://github.com/alibaba/dragonwell11/issues/432)           |
|[Backport] 8255020: Minor updates to docs jdk.incubator.vector                                                                                  |[Issue#431]( https://github.com/alibaba/dragonwell11/issues/431)           |
|[Backport] 8244186: assertion failure test/jdk/javax/net/ssl/DTLS/RespondToRetransmit.java                                                      |[Issue#414]( https://github.com/alibaba/dragonwell11/issues/414)           |
|[Backport] 8242491: C2: assert(v2->bottom_type() == vt) failed: mismatch when creating MacroLogicV                                              |[Issue#413]( https://github.com/alibaba/dragonwell11/issues/413)           |
|[Backport] 8250745: assert(eval_map.contains(n)) failed: absent                                                                                 |[Issue#412]( https://github.com/alibaba/dragonwell11/issues/412)           |
|[Backport] 8223347: Integration of Vector API (Incubator)                                                                                       |[Issue#294]( https://github.com/alibaba/dragonwell11/issues/294)           |
|[Backport] 8239009: C2: Don't use PSHUF to load scalars from memory on x86                                                                      |[Issue#381]( https://github.com/alibaba/dragonwell11/issues/381)           |
|[Backport] 8242492: C2: Remove Matcher::vector_shift_count_ideal_reg()                                                                          |[Issue#352]( https://github.com/alibaba/dragonwell11/issues/352)           |
|[Backport] 8241434: x86: Fix Assembler::emit_operand asserts for XMM registers                                                                  |[Issue#374]( https://github.com/alibaba/dragonwell11/issues/374)           |
|[Backport] 8242070: AArch64: Fix a typo introduced by JDK-8238690                                                                               |[Issue#376]( https://github.com/alibaba/dragonwell11/issues/376)           |
|[Backport] 8238690: C2: Handle vector shifts by constant and non-constant scalar uniformly                                                      |[Issue#373]( https://github.com/alibaba/dragonwell11/issues/373)           |
|[Backport] 8242073: x86_32 build failure after JDK-8241040                                                                                      |[Issue#369]( https://github.com/alibaba/dragonwell11/issues/369)           |
|[Backport] 8241040: Support for AVX-512 Ternary Logic Instruction.                                                                              |[Issue#367]( https://github.com/alibaba/dragonwell11/issues/367)           |
|[Backport] 8239008: C2: Simplify Replicate support for sub-word types on x86                                                                    |[Issue#365]( https://github.com/alibaba/dragonwell11/issues/365)           |
|[Backport] 8238680: C2: Remove redundant AD instructions for Replicate nodes                                                                    |[Issue#363]( https://github.com/alibaba/dragonwell11/issues/363)           |
|[Backport] Subset of 8223320 for VectorAPI: 8223347                                                                                             |[Issue#361]( https://github.com/alibaba/dragonwell11/issues/361)           |
|[Backport] 8241042: x86_64: Improve Assembler generation.                                                                                       |[Issue#350]( https://github.com/alibaba/dragonwell11/issues/350)           |
|[Backport] 8234891: AArch64: Fix build failure after JDK-8234387                                                                                |[Issue#348]( https://github.com/alibaba/dragonwell11/issues/348)           |
|[Backport] VectorAPI: 8240248: Extend superword reduction optimizations for x86                                                                 |[Issue#304]( https://github.com/alibaba/dragonwell11/issues/304)           |
|[Backport] VectorAPI: 8236443: Issues with specializing vector register type for phi operand with generic operands                              |[Issue#302]( https://github.com/alibaba/dragonwell11/issues/302)           |
|[Backport] VectorAPI: 8236364: TEMP vector registers could be incorrectly assigned upper bank xmm registers after Generic Operands (JDK-8234391)|[Issue#300]( https://github.com/alibaba/dragonwell11/issues/300)           |
|[Backport] 8235756: C2: Merge AD instructions for DivV, SqrtV, and FmaV nodes                                                                   |[Issue#292]( https://github.com/alibaba/dragonwell11/issues/292)           |
|[Backport] 8235825: C2: Merge AD instructions for Replicate nodes                                                                               |[Issue#286]( https://github.com/alibaba/dragonwell11/issues/286)           |
|[Backport] 8235688: C2: Merge AD instructions for AddV, SubV, and MulV nodes                                                                    |[Issue#290]( https://github.com/alibaba/dragonwell11/issues/290)           |
|[Backport] 8235719: C2: Merge AD instructions for ShiftV, AbsV, and NegV nodes                                                                  |[Issue#287]( https://github.com/alibaba/dragonwell11/issues/287)           |
|[Backport] 8235824: C2: Merge AD instructions for AddReductionV and MulReductionV nodes                                                         |[Issue#284]( https://github.com/alibaba/dragonwell11/issues/284)           |
|[Backport] 8235405: C2: Merge AD instructions for different vector operations                                                                   |[Issue#282]( https://github.com/alibaba/dragonwell11/issues/282)           |
|[Backport] 8234391: C2: Generic vector operands                                                                                                 |[Issue#277]( https://github.com/alibaba/dragonwell11/issues/277)           |
|[Backport] 8234392 C2: Extend Matcher::match_rule_supported_vector() with element type information                                              |[Issue#278]( https://github.com/alibaba/dragonwell11/issues/278)           |
|[Backport] 8234394: C2: Dynamic register class support in ADLC                                                                                  |[Issue#269]( https://github.com/alibaba/dragonwell11/issues/269)           |
|[Backport] 8234387: C2: Better support of operands with multiple match rules in AD files                                                        |[Issue#268]( https://github.com/alibaba/dragonwell11/issues/268)           |
|[QuickStart] Add startupProbe support and disable Quickstart by environment variable                                                            |[Issue#521]( https://github.com/dragonwell-project/dragonwell11/issues/521)|
|[Misc] Update serverless-adapter.jar in Git Action                                                                                              |[Issue#345]( https://github.com/dragonwell-project/dragonwell11/issues/345)|
|[Backport] 8222090: Add Hygon Dhyana processor support                                                                                          |[Issue#516]( https://github.com/dragonwell-project/dragonwell11/issues/516)|
|[Backport] 8267517: async logging for stdout and stderr                                                                                         |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8273610: LogTestFixture::restore_config() should not restore options                                                                 |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8269865: Async UL needs to handle ERANGE on exceeding SEM_VALUE_MAX                                                                  |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8267952: async logging supports to dynamically change tags and decorators                                                            |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8269064: Dropped messages of AsyncLogWriter cause                                                                                    |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8268638: semaphores of AsyncLogWriter may be broken when JVM is exiting                                                              |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8268852: AsyncLogWriter should not overide                                                                                           |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8268165: AsyncLogging will crash if rotate() fails                                                                                   |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8267926: AsyncLogGtest.java fails on assert with:                                                                                    |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8229517: Support for optional asynchronous/buffered                                                                                  |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8266503: [UL] Make Decorations safely copy-able and                                                                                  |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8266536: Provide a variant of os::iso8601_time which                                                                                 |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8256008: UL does not report anything if disk writing                                                                                 |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8256178: Add RAII object for file lock                                                                                               |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Backport] 8255756: Disabling logging does unnecessary work                                                                                     |[Issue#514]( https://github.com/dragonwell-project/dragonwell11/issues/514)|
|[Misc] Update dragonwell links to new org                                                                                                       |[Issue#510]( https://github.com/dragonwell-project/dragonwell11/issues/510)|
|[QuickStart] Add Quickstart tests                                                                                                               |[Issue#345]( https://github.com/dragonwell-project/dragonwell11/issues/345)|
|[EagerAppCDS] Add EagerAppCDS tests                                                                                                             |[Issue#345]( https://github.com/dragonwell-project/dragonwell11/issues/345)|
|[Misc] Enable serverless-adapter build in aciton workflow                                                                                       |[Issue#497]( https://github.com/dragonwell-project/dragonwell11/issues/497)|
|[QuickStart] QuickStart implementation                                                                                                          |[Issue#345]( https://github.com/dragonwell-project/dragonwell11/issues/345)|
|[EagerAppCDS] EagerAppCDS implementation                                                                                                        |[Issue#345]( https://github.com/dragonwell-project/dragonwell11/issues/345)|
|[Backport] 8218029: [TESTBUG] Use -Djava.class.path= to specify empty -cp in CDS tests                                                          |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Misc] Fix CDS test failures                                                                                                                    |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Backport] 8221351: Crash in KlassFactory::check_shared_class_file_load_hook                                                                    |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Misc] Introduce a ClassLoader instance signature mechanism                                                                                     |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Backport] Port missing tests from upstream for the JDK11 port: 8218751: Do not store original classfiles inside the CDS archive                |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Wisp] Fix test/jdk/java/dyn tests                                                                                                              |[Issue#405]( https://github.com/dragonwell-project/dragonwell11/issues/405)|
|[Backport] JDK-8213587: Speed up CDS dump time by using resizable hashtables                                                                    |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|
|[Backport] 8232069: Enable CDS even when UseCompressedClassPointers and/or UseCompressedOops are false                                          |[Issue#402]( https://github.com/dragonwell-project/dragonwell11/issues/402)|













# 11.0.18.14
```
openjdk version "11.0.18.14" 2023-01-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-11.0.18.14+9-GA (build 11.0.18.14+9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-11.0.18.14+9-GA (build 11.0.18.14+9, mixed mode)
```

# 特性
## Runtime:
1. Wisp: 修复 WispThreadCompositeData.getCompositeData() 抛 NPE 的问题。
2. Wisp: 支持不同协程阻塞在同一个socket的读和写事件上，`-Dcom.alibaba.wisp.separateIOPoller=true`开启。
3. 增加了功能类似JAVA_TOOL_OPTIONS环境变量：DRAGONWELL_JAVA_TOOL_OPTIONS和DRAGONWELL_JAVA_TOOL_OPTIONS_JDK_ONLY，但是特定于Alibaba Dragonwell. DRAGONWELL_JAVA_TOOL_OPTIONS_JDK_ONLY如果设置为true的话,意味着DRAGONWELL_JAVA_TOOL_OPTIONS对于jdk自带的工具如jps,jmap,jstat等不起作用，但是其它java应用生效
## RISC-V:
1. 发布 Dragonwell11 的 RISC-V 版本。

# 提交记录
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
# 特性
## Wisp
- 修复 crash 在 java_lang_Thread::get_thread_status() 的问题
- 支持 SocketChannel 和 Pipe 的协程切换
- 适配 Thread.stackSize

# 提交记录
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

- 支持在wisp下获取线程状态和使用 `ThreadMxbean` API
- 支持ZUnmapBadViews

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
- 修复在 sampleobjectallocations 禁用情况下，通过 JCMD 启动时 ObjectProfiling 功能的非预期行为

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
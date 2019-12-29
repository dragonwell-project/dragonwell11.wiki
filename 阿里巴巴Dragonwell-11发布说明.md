# 11.0.5.1-preview
```
```
## 特性
### JFR Object Profiling
> TODO

### Serviceability支持
- jmap的dump子命令支持“mini”选项，可以在做heapdump时忽略掉原始类型数组的内容，详情请参考jmap工具的帮助信息。
- 增加了参数ArrayAllocationWarningSize，默认值为512M。当分配的对象大小超过该值的时候，标准输出里会显示分配的堆栈。该参数可以通过jinfo动态修改
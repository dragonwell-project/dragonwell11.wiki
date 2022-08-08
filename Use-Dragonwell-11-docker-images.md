# List of Dragonwell 11 images
Below are Docker images published on Aliyun, more images are coming.\
You may [raise a Dragonwell 11 bug](https://github.com/alibaba/dragonwell11/issues) to ask for an image of your OS/arch.

| Image:Tag | arch | OS | slim? |
|---|---|---|---|
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-extended-11.0.16.12_jdk-11.0.16-ga_alpine_x86_64 | x86_64 | alpine | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-extended-11.0.16.12_jdk-11.0.16-ga_aarch64_slim | aarch64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-extended-11.0.16.12_jdk-11.0.16-ga_x86_64_slim | x86_64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-extended-11.0.16.12_jdk-11.0.16-ga_aarch64 | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-extended-11.0.16.12_jdk-11.0.16-ga_x86_64 | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-standard-11.0.16.12_jdk-11.0.16-ga_alpine_x86_64 | x86_64 | alpine | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-standard-11.0.16.12_jdk-11.0.16-ga_aarch64_slim | aarch64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-standard-11.0.16.12_jdk-11.0.16-ga_x86_64_slim | x86_64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-standard-11.0.16.12_jdk-11.0.16-ga_aarch64 | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-standard-11.0.16.12_jdk-11.0.16-ga_x86_64 | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.15.11.9_jdk-11.0.15-ga_alpine_x86_64 | x86_64 | alpine | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.15.11.9_jdk-11.0.15-ga_aarch64_slim | aarch64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.15.11.9_jdk-11.0.15-ga_x86_64_slim | x86_64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.15.11.9_jdk-11.0.15-ga_aarch64 | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.15.11.9_jdk-11.0.15-ga_x86_64 | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.13.9_jdk-11.0.13-ga_alpine_x86_64 | x86_64 | alpine | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.13.9_jdk-11.0.13-ga_aarch64_slim | aarch64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.13.9_jdk-11.0.13-ga_x86_64_slim | x86_64 | centos | Yes |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.13.9_jdk-11.0.13-ga_aarch64 | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.13.9_jdk-11.0.13-ga_x86_64 | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.12.8_jdk-11.0.11-ga | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.12.8_jdk-11.0.11-ga | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.11.7_jdk-11.0.11-ga | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:dragonwell-11.0.11.7_jdk-11.0.11-ga | aarch64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:11.0.10.5-GA | x86_64 | centos | No |
| registry.cn-hangzhou.aliyuncs.com/dragonwell/dragonwell:11.0.10.5-GA | aarch64 | centos | No |
| registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.9.4-GA_alpine_x86_64 | x86_64 | alphine | No|
| registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.7.2-GA_alpine_x86_64 | x86_64 | alphine | No|
| registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.5.1-preview_alpine_x86_64 | x86_64 | alphine | No |

# Pull the image
For example:
```
docker pull registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.5.1-preview_alpine_x86_64
```

# Run in command line
Just like other images
```
$ sudo docker run -v $PWD:$PWD -it --rm registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.5.1-preview_alpine_x86_64 /bin/sh
```

# `FROM` as base image
Just change the `FROM` line like below:

```
FROM registry.cn-shanghai.aliyuncs.com/dragonwell/dragonwell11:11.0.5.1-preview_alpine_x86_64
# balabala...
```
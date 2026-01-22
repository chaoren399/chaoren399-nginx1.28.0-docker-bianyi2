# Docker Nginx 1.28.0 编译版本 README

基于您提供的项目文件结构，这是一个 Nginx 1.28.0 的 Docker 镜像编译版本项目。

## 📋 项目概述

- **项目名称**: nginx1.28.0-docker-bianyi (Nginx 1.28.0 Docker 编译版)
- **主要组件**: 
  - Nginx 1.28.0
  - OpenSSL 1.1.1w
  - zlib 1.3
  - pcre2 10.42

## 🚀 快速开始

sh  build.sh 
直接打包镜像到 仓库

### 构建镜像
```bash
docker build -t nginx:1.28.0-custom .
```


### 运行容器
```bash
docker run -d -p 80:80 -p 443:443 nginx:1.28.0-custom
```


## 🔧 编译配置

此 Nginx 版本已预编译以下模块和依赖：

- **Nginx版本**: 1.28.0
- **OpenSSL**: 1.1.1w (支持TLS功能)
- **zlib**: 1.3 (压缩功能)
- **PCRE2**: 10.42 (正则表达式支持)

## 📁 目录结构说明

- [Dockerfile](file://D:\03-code\1-docker\nginx1.28.0-docker-bianyi\Dockerfile): 主要的Docker构建文件
- `docker-entrypoint.sh`: Docker容器入口脚本
- `src/`: 源代码目录
  - [nginx-1.28.0.tar.gz](file://D:\03-code\1-docker\nginx1.28.0-docker-bianyi\nginx-1.28.0.tar.gz): Nginx源码包
  - `openssl-1.1.1w.tar.gz`: OpenSSL库源码
  - `zlib-1.3.tar.gz`: zlib压缩库源码
  - `pcre2-10.42.tar.gz`: Perl兼容正则表达式库源码

## ⚙️ 自定义配置

您可以修改 [Dockerfile](file:///D%3A/03-code/1-docker/nginx1.28.0-docker-bianyi/Dockerfile) 中的参数来调整Nginx编译选项，包括添加额外的模块或修改默认安装路径。

## 🛠️ 维护说明

- 所有依赖库都打包在 [src](file:///D%3A/03-code/1-docker/nginx1.28.0-docker-bianyi/src) 目录中
- Docker构建过程会自动下载并编译所需组件
- 使用 [docker-entrypoint.sh](file:///D%3A/03-code/1-docker/nginx1.28.0-docker-bianyi/docker-entrypoint.sh) 脚本来初始化容器运行环境

## 📝 备注

此版本的Nginx是自定义编译版本，适用于需要特定模块或功能的部署场景。

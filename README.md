# 我的个人主页项目

这是一个使用 HTML 和 Nginx 搭建的简单个人主页，用于完成本次 Docker 和 Git 实践任务。

##  项目说明及运行方式

本项目包含一个静态网页，通过 Nginx 镜像托管。运行方式如下：

### 方式一：使用 Dockerfile 单容器运行
在项目目录下执行以下命令：

```bash
# 1. 构建镜像
docker build -t my-homepage:v1 .

# 2. 运行容器（将宿主机 12312 端口映射到容器 80 端口）
docker run -d -p 12312:80 --name my-web my-homepage:v1
---

## 🖼️ 访问截图

![访问截图](./image.png)
![访问截图](./image.png)

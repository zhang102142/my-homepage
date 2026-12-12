# 个人主页 · Docker 部署实践

作者：张心悦 · 计算机科学与技术 · 学号 2026404590

一个纯 HTML 个人主页，完成从镜像构建到 Docker Compose 双容器编排的完整部署练习。

## 目录结构

```
my-homepage/
├── index.html            # 个人主页（纯 HTML）
├── Dockerfile            # web 镜像：nginx + 页面
├── nginx.conf            # proxy 容器的反向代理配置
├── docker-compose.yml    # web + proxy 两个服务
├── images/
│   └── screenshot.png    # 运行截图
└── README.md
```

## 快速开始

### 方式一：单容器（任务三）

```bash
docker build -t my-homepage:1.0 .
docker run -d --name my-homepage -p 12312:80 my-homepage:1.0
```

浏览器打开 <http://localhost:12312> 即可看到页面。

### 方式二：Compose 两容器（任务五）

```bash
docker compose up -d --build
# 访问 http://localhost:12312
docker compose down
```

`web` 只在内网提供页面、不发布端口；`proxy` 发布宿主机 `12312`，并反向代理到 `web:80`。

## 任务三：Dockerfile

Dockerfile 全文：

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

### 1. 每条指令分别做什么

| 指令 | 作用 |
|---|---|
| `FROM nginx:1.27-alpine` | 指定基础镜像：nginx 1.27 的 Alpine 版。构建从这里开始，后面的指令都基于它 |
| `COPY index.html /usr/share/nginx/html/index.html` | 把构建上下文里的 `index.html` 复制进镜像的 nginx 默认站点目录，覆盖镜像自带的首页 |
| `EXPOSE 80` | 声明容器内的服务监听 80 端口（元数据/文档，不发布端口） |

没有写 `CMD`，因为继承了 `nginx` 基础镜像默认的 `CMD ["nginx", "-g", "daemon off;"]`，容器启动时前台运行 nginx。

### 2. 为什么选 nginx？页面文件放哪个目录？

- nginx 官方镜像开箱即用地提供静态文件服务，默认站点目录固定、配置简单，体积小（alpine 版约 20 MB），适合只放一张静态页面；
- 页面文件放在容器内 **`/usr/share/nginx/html/`**，入口文件为 `index.html`；
- 用 `COPY` 把它打进镜像，运行时不需要额外的卷挂载。

### 3. `EXPOSE` 和端口映射的区别

- `EXPOSE 80` 只是**声明/文档**，告诉使用者这个镜像里的服务监听 80，不会真的把端口开放到宿主机；容器之间本来就能通过容器 IP 互访；
- `docker run -p 12312:80`（或 Compose 的 `ports`）才真正建立**宿主机端口到容器端口的映射**，浏览器才能通过 `localhost:12312` 访问；
- 只写 `EXPOSE`、不写 `-p`，宿主机上访问不到。

### 4. 改了页面为什么要重新构建？只重启行不行？

不行。`COPY` 是在**构建时**把文件写进镜像层的；容器运行时用的是镜像里那份文件的副本。

- `docker restart` / `docker start` 只是重启同一个容器，用的还是旧镜像，页面不会变；
- 必须重新 `docker build` 生成新镜像，再用新镜像启动（`docker run` 新容器，或 `docker compose up -d --build`）；
- 例外：如果用卷把 `index.html` 挂载进容器，修改挂载文件后刷新页面就能生效，不必重建镜像。

### 5. `ENV` 是什么？

`ENV` 用于在**构建镜像时设置环境变量**，变量会写进镜像配置，容器运行时默认继承，也可以用 `docker run -e KEY=value`（或 Compose 的 `environment`）覆盖。

```dockerfile
ENV APP_ENV=production
```

需要设置环境变量的典型场景：不同环境用不同配置（开发/生产）、不想改代码就切换行为、把配置从镜像里外置出来。注意不要把密码、密钥写进 `ENV`，它们会留在镜像层和历史记录里。

本作业页面是纯静态的，用不到 `ENV`，所以 Dockerfile 没有加；上面的写法是它的用法说明。

## 任务四：镜像仓库、命名空间与版本

### 1. `nginx:1.27-alpine` 和 `nginx:latest` 的区别

- `nginx:latest` 是**浮动标签**，会随着官方发布不断指向新版本，今天构建和明天构建可能得到不同镜像，结果不可复现；
- `nginx:1.27-alpine` 是**固定版本**，任何时候拉到的都是同一个主版本，构建结果可复现、可回滚；
- 后缀 `alpine` 表示基于 Alpine Linux（musl libc）的精简镜像，体积最小。

### 2. `alpine`、`slim`、`bookworm` 后缀

| 后缀 | 含义 |
|---|---|
| `alpine` | 基于 Alpine Linux，体积最小（几 MB～几十 MB），用 musl libc，部分依赖 glibc 的软件需要额外处理 |
| `slim` | 基于 Debian 的精简版，去掉文档和部分工具，体积比完整版小，仍是 glibc，兼容性好 |
| `bookworm` | Debian 12 的代号，指完整版 Debian 基础镜像，工具齐全、体积最大 |

### 3. `library/nginx` 和 `bitnami/nginx` 的区别

- `library/nginx` 是 Docker 官方镜像（`library` 是官方镜像的命名空间）：Docker 团队维护，配置路径和默认行为与 nginx 官方一致，文档/教程最多，默认以 root 运行、站点目录 `/usr/share/nginx/html`；
- `bitnami/nginx` 是 Bitnami 维护的镜像：默认以非 root 用户运行、目录结构不同（如 `/opt/bitnami/nginx`）、默认配置更偏安全加固，适合生产环境，有些用法与官方镜像不一致。

### 4. 本作业的选择与理由

选 **Docker Hub 官方命名空间 `library/nginx`**、版本 **`1.27-alpine`**：

1. 官方维护、更新及时，教程和排错资料最多，适合第一次部署；
2. 固定到 1.27（而不是 `latest`），构建结果可复现，不会因为上游更新导致页面突然跑不起来；
3. alpine 版体积小，静态页面用它足够；
4. 与 Dockerfile 中 `FROM nginx:1.27-alpine` 保持一致，单容器和 Compose 用的是同一个镜像。

## 任务五：Compose 两个容器

`docker-compose.yml` 定义了两个服务：

```yaml
services:
  web:                 # 跑页面的容器
    build: .
    container_name: my-web
    restart: always

  proxy:               # 反向代理容器，唯一发布端口的服务
    image: nginx:1.27-alpine
    container_name: my-proxy
    ports:
      - "12312:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - web
    restart: always
```

```nginx
# nginx.conf：proxy 容器的配置
server {
    listen 80;
    location / {
        proxy_pass http://web:80;   # 用服务名访问 web
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 1. docker-compose 是什么？比手动起容器好在哪？

Compose 是**用 YAML 声明多容器应用**的工具：一条 `docker compose up -d` 就能按定义创建网络、启动全部容器；`down` 一键清理。

相比手动 `docker run`：不用记一长串参数、不用手动 `docker network create`、服务之间的依赖和网络自动处理好，配置进 Git 后任何人拿到仓库都能用同一条命令复现。

### 2. 两个服务怎么定义？哪个需要发布端口？

- `web`：`build: .`，用仓库里的 Dockerfile 构建镜像，只在内网提供页面；
- `proxy`：用官方 nginx 镜像，挂载 `nginx.conf`，通过 `ports: "12312:80"` 发布端口；
- **只有 proxy 需要发布端口**，因为浏览器只需要访问 proxy；web 只被 proxy 访问，不暴露到宿主机。

### 3. proxy 如何用服务名访问 web？为什么 web 不用发布端口？

- Compose 启动时把两个容器接到同一个**默认网络**，并给每个服务注册 DNS 名称；
- proxy 的配置里写 `proxy_pass http://web:80;`，Docker 的内嵌 DNS 会把 `web` 解析成 web 容器的 IP，proxy 直接通过容器网络访问它的 80 端口；
- 发布端口（`ports`）只是把容器端口映射到宿主机，供**外部**访问；容器之间在同一网络里靠 IP/服务名直连，不受发布端口影响，所以 web 不需要 `ports`。这也更安全——web 不会直接暴露到宿主机。

### 4. 两个容器默认在什么网络里？服务名怎么解析成 IP？

- Compose 会创建一个名为 `<项目名>_default` 的 **bridge 网络**（项目名默认取目录名），所有服务默认加入这个网络；
- Docker 在该网络里内置 DNS（容器内看到的 `127.0.0.11`），把服务名解析成对应容器的 IP；同一网络里的容器还可以互相用服务名、别名访问。

### 5. `depends_on` 能保证 web 已经准备好接收请求吗？

不能。`depends_on` 只控制**启动顺序**（先启动 web 再启动 proxy），不等待 web 里的进程真正监听端口。

proxy 可能先于 web 就绪，此时访问可能拿到 502。解决办法：给 web 配置 `healthcheck`，并用 `depends_on` 的 `condition: service_healthy` 等待健康；或者接受短暂 502，等 web 起来后自动恢复（nginx 会返回错误页，刷新即正常）。

## 运行截图

![运行截图](images/screenshot.png)

## 自检

- [x] `http://localhost:12312` 能正常打开
- [x] README 回答了任务三、四、五的问题
- [x] Compose 能同时启动 web 和 proxy
- [x] 能讲清 proxy 是怎么找到 web 的（服务名 + 默认网络 DNS）
- [x] 仓库公开，提交 ≥ 3 次

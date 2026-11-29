# ruoyi-vue-pro 本地开发

`backend/` 是 Java 后端。在 IntelliJ IDEA 中打开 `backend/pom.xml` 即可导入 Maven 多模块工程。默认构建包含系统管理和基础设施模块，商城、支付等可选模块的源码也在其中。

`frontend/` 是 Vue 3、TypeScript 和 Vite 的空白工程。直接编辑 `frontend/src/App.vue` 即可设计第一个页面。入口 `src/main.ts` 已挂载这个组件。原仓库自带的 5 个界面和接口参考文件保存在 `frontend/reference/`。

## 开始设计

在项目根目录打开 PowerShell。Docker Desktop 运行后，启动 Java 后端、MySQL 和 Redis。

```powershell
docker compose up -d
```

在另一个终端启动前端。首次安装或依赖发生变化时，在 `frontend` 目录先执行 `npm.cmd ci`。

```powershell
cd frontend
npm.cmd run dev
```

打开 <http://127.0.0.1:5173>。入口初始为空白，保存页面代码时会自动刷新。开发环境已把 `/admin-api` 和 `/app-api` 代理到 <http://127.0.0.1:48080>。前端请求可以直接使用相对路径，例如用 `fetch('/admin-api/system/tenant/simple-list')` 读取已启用的租户列表。后端接口说明在 <http://127.0.0.1:48080/doc.html>。

## 修改后端后重新构建

在项目根目录执行以下命令。Maven Wrapper 会使用本机 JDK 编译，Compose 使用 Java 8 容器运行生成的 JAR。

```powershell
cd backend
.\mvnw.cmd '-Dmaven.test.skip=true' package
cd ..
docker compose up -d --build yudao-server
```

MySQL 首次启动时会自动导入 `backend/sql/mysql/` 中的业务表和 Quartz 表。连接凭据在根目录的本机 `.env`，数据保存在本项目的 Docker 卷中。用 `docker compose logs -f yudao-server` 查看后端启动日志，`docker compose stop` 停止后端和数据库。在前台运行 Vite 的终端中按 Ctrl+C 即可停止前端。

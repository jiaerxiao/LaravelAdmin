# LaravelAdmin

基于 Laravel、Inertia 和 React 的后台管理项目基础工程，使用 TypeScript 开发前端，并集成角色与权限管理能力。

当前处于初始化阶段，包含欢迎页、用户模型、权限数据表迁移及基础开发工具。后台业务页面和登录流程尚未实现。

## 技术栈

| 分类 | 技术 |
| --- | --- |
| 后端 | Laravel 13、PHP 8.5 |
| 前后端连接 | Inertia.js 3 |
| 前端 | React 19、TypeScript |
| UI | Tailwind CSS 4、shadcn/ui、Base UI |
| 构建工具 | Vite Plus 1.4 |
| 权限管理 | Spatie Laravel Permission 8 |
| 路由类型生成 | Laravel Wayfinder |
| 测试与质量检查 | Pest 5、Pint、Larastan |

## 环境要求

- PHP 8.5 及项目依赖所需扩展。
- Composer 2。
- Node.js 22（建议 22.12 或更高版本）及 npm。
- MySQL，以及对应的 PHP PDO 驱动；测试使用 SQLite 内存数据库，需要 PDO SQLite 扩展。

## 本地安装

### 1. 克隆仓库

```bash
git clone git@github.com:jiaerxiao/LaravelAdmin.git
cd LaravelAdmin
```

也可以从 Gitee 克隆：

```bash
git clone git@gitee.com:jiaerxiao/laravel-admin.git
cd laravel-admin
```

### 2. 安装后端依赖并配置环境

```bash
composer install
```

如果尚未生成 `.env`，复制环境配置模板：

```bash
cp .env.example .env
```

创建本地 MySQL 数据库，并在 `.env` 中设置连接信息：

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

然后生成应用密钥并执行迁移：

```bash
php artisan key:generate --no-interaction
php artisan migrate --no-interaction
```

默认会创建用户、会话、缓存、队列以及角色权限相关数据表。当前没有预设管理员账号。

### 3. 安装前端依赖并启动

```bash
npm install
composer run dev
```

开发服务的访问地址以终端输出为准。

也可以分别在两个终端启动后端与前端：

```bash
php artisan serve --no-interaction
```

```bash
npm run dev
```

已有正确的 `.env` 和可连接的数据库时，可使用 `composer run setup` 安装依赖、生成应用密钥、执行迁移并构建前端。该命令会重新生成应用密钥，适用于首次初始化。

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `composer run dev` | 启动本地开发环境 |
| `npm run build` | 构建前端资源 |
| `npm run build:ssr` | 构建前端与 SSR 资源 |
| `npm run check` | 前端代码检查 |
| `npm run check:fix` | 自动修复前端代码问题 |
| `npm run types:check` | TypeScript 类型检查 |
| `composer run lint` | PHP 代码格式化 |
| `composer run types:check` | PHP 静态分析 |
| `php artisan test --compact` | 运行应用测试 |
| `composer test` | PHP 格式检查、静态分析及测试 |
| `composer run ci:check` | 前端检查、类型检查及 PHP 检查与测试 |

## 目录结构

```text
app/                    后端模型、中间件与服务提供者
config/                 应用及扩展包配置
database/               数据库迁移、工厂与种子
resources/
  css/                  全局样式
  js/
    components/         React 组件
    lib/                前端工具函数
    pages/              Inertia 页面
    types/              TypeScript 类型定义
  views/                Blade 入口模板
routes/                 Web 与控制台路由
tests/                  功能测试与单元测试
```

Wayfinder 生成的 `resources/js/actions`、`resources/js/routes` 和 `resources/js/wayfinder` 已加入 Git 忽略规则，由构建工具生成。

## 代码仓库

- [GitHub](https://github.com/jiaerxiao/LaravelAdmin)
- [Gitee](https://gitee.com/jiaerxiao/laravel-admin)

本地环境文件 `.env`、依赖目录 `vendor` / `node_modules` 和构建产物 `public/build` 已加入 Git 忽略规则。

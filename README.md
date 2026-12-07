# edgetunnel (Cloudflare Pages · GitHub 自动部署)

基于开源项目 [cmliu/edgetunnel](https://github.com/cmliu/edgetunnel) 整理的个人仓库，用于通过 **GitHub → Cloudflare Pages** 自动构建部署。

`_worker.js` 位于仓库根目录，Pages 会以 Advanced Mode 直接把它作为 Worker 运行，**无需任何构建命令**。

> 仅用于学习研究和合法用途，请遵守所在地法律法规及 Cloudflare 服务条款。

## 仓库结构

```
.
├── _worker.js        # 核心 Worker（Pages 会自动接管请求）
├── wrangler.toml     # 可选：用于 wrangler 部署到 Workers
├── CHANGELOG
├── LICENSE
├── .gitignore
└── README.md
```

## 部署步骤（GitHub 集成自动部署）

### 1. 推送到 GitHub

把本目录推到你自己的 GitHub 仓库（公开或私有均可）：

```bash
git init -b main
git add .
git commit -m "init edgetunnel"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

### 2. 在 Cloudflare 创建 Pages 项目

1. 登录 https://dash.cloudflare.com → **Workers 和 Pages** → **创建** → **Pages** → **连接到 Git**
2. 授权 GitHub，选择刚推送的仓库
3. 按如下填写构建设置：
   - **框架预设 (Framework preset)**：`None`
   - **构建命令 (Build command)**：留空
   - **构建输出目录 (Build output directory)**：`/`（根目录）
4. 展开 **环境变量（高级）**，添加：
   - `ADMIN` = 你的后台管理密码（**必填**）
   - `UUID` = 自定义 UUIDv4（可选，不填自动生成）
5. 点击 **保存并部署**

> 注意：只填 `ADMIN` 即可先跑通，其它变量按需再加，方便排错。

### 3. 绑定 KV 命名空间

1. 左侧 **存储和数据库** → **Workers KV** → 创建一个命名空间（名字随意，例如 `edgetunnel-prod-kv`）
2. 回到 Pages 项目 → **设置** → **绑定** → **+ 添加** → **KV 命名空间**
   - **变量名称**：`KV`（大小写必须一致）
   - **KV 命名空间**：选择刚创建的
3. **保存** 后到 **部署** 选项卡 → **重试部署 / 重新部署**（绑定与变量在下次部署才生效）

### 4. 访问后台

打开：

```
https://<项目名>.pages.dev/admin
```

输入 `ADMIN` 密码登录，复制订阅链接导入客户端（v2rayN / v2rayNG / Shadowrocket / Clash Verge 等）。

## 常用环境变量

| 变量名 | 必填 | 说明 |
| --- | --- | --- |
| `ADMIN` | 是 | 后台登录密码 |
| `UUID` | 否 | 固定 UUIDv4；不填自动生成 |
| `KEY` | 否 | 快速订阅路径密钥 |
| `HOST` | 否 | 自定义节点域名，支持多个 |
| `PATH` | 否 | 自定义节点路径 |
| `PROXYIP` | 否 | 自定义 ProxyIP |
| `OFF_LOG` | 否 | 设为 `1` 关闭日志 |
| `DEBUG` | 否 | 设为 `1` 或 `true` 输出调试日志 |

## 绑定自定义域名（可选）

1. Pages 项目 → **自定义域** → **设置自定义域**
2. 填入二级域名（如 `edt.example.com`，**不要用根域名**）
3. 按提示添加 CNAME：`edt` → `<项目名>.pages.dev`，然后 **激活域**，等待证书签发

## 更新上游代码

`_worker.js` 更新时，从上游 [cmliu/edgetunnel](https://github.com/cmliu/edgetunnel) 拉取最新 `_worker.js` 覆盖并 push 即可，Cloudflare 会自动重新部署：

```bash
git add _worker.js
git commit -m "update _worker.js from upstream"
git push
```

也可在 GitHub 用 **Sync fork**（若你是 Fork 方式）保持同步。

## 常见问题

- **改了变量/KV 不生效**：环境变量和绑定都在下一次部署生效，必须重新部署。
- **KV 绑定名**：必须是 `KV`，不是命名空间的名字。
- **1101 错误**：多为未配置 `ADMIN` 或 KV 绑定缺失/名称错误。
- **pages.dev 打不开**：部分地区 DNS 污染，建议绑定自己的二级域名。
- **Windows 保存**：确保文件名是 `_worker.js` 而非 `_worker.js.txt`。

## 许可与致谢

代码版权归原作者 [cmliu](https://github.com/cmliu/edgetunnel) 所有，遵循仓库内 `LICENSE`。本仓库仅为个人部署用途的整理。

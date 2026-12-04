# custom-v0.2.17 — 魔改交互减负与图形化配置工作台升级

## 新功能与体验优化

### 1. Visual Config Builder（图形化配置工作台升级）
- **新增「流量拓扑总览」**：三列联动展示 `入站 → 路由规则 → 出站`，点击任意节点高亮关联链路，自动标记公网/本机回环入站及**闲置出站**。
- **长页面改 Tabs 分区 + JSON Diff**：拆分为 `入站 / 出站 / 路由规则 / DNS / 保留字段` 5 个 Tab，移除重复的 DNS 摘要卡；吸底保存栏支持未保存计数、**一键撤销全部**与 **Monaco 左右 JSON Diff 对比**。
- **右侧滑出 Drawer 编辑**：入站、出站、路由编辑全部改为右侧 Drawer；隐藏无意义空 Tab；入站监听地址新增 **`公网 (0.0.0.0)` / `仅本机 (127.0.0.1)`** 一键切换，sing-box Hysteria2 默认监听 `127.0.0.1`。
- **分享链接与 Mixed 提效**：出站粘贴分享链接即贴即解析，并支持勾选**顺便为指定入站创建路由规则**；Mixed 分享链接自动带出绑定节点的 IP/域名快捷选项。

### 2. 「一键搭建节点」闭环瘦身
- 4 步向导压缩为 **2 步 + 结果页**（带可点击 Stepper），支持传入节点自动预填，协议卡片整卡可点选，Reality/TLS 高级项默认折叠。
- 新增 **「同时授权给 Internal Squads（多选）」**，部署后自动把新入站加入所选分组，订阅立即可见。
- 选中 `sing-box Hysteria2` 时可勾选**自动创建默认端口跳跃池（UDP 20000–29999）**。
- 结果页新增「继续配置一键中转」快捷引导。

### 3. 「一键中转（Relay）」单页化与已有中转管理
- 5 步向导合并为**单页实时链路预览**，选节点自动带出首个入站，粘贴 URI 即时预览 `客户端 → 入口 Node → 落地节点`。
- 新增 **「当前中转列表」Tab**：列出当前 Xray Profile 已生效中转规则，支持**一键更换落地**（自动替换旧规则并清理闲置出站）或**一键解除中转**。

### 4. 「用户专属线路（GOST 限速 / HY2 端口跳跃）」精简与智能预填
- 顶部两大段说明收进「原理与说明」折叠按钮；新增按节点汇总的 **GOST 运行状态条**（不再每行单独轮询）。
- 全宽 Tabs 布局（`用户专属线路` / `限速策略` / `端口跳跃池`），新增搜索框与按节点筛选（支持 URL 参数 `?nodeUuid=` / `?q=` 联动跳转），用户映射上限扩至 500。
- 新建线路弹窗实现单选项自动预填（节点 / 入站 / 兼容 Host / 跳跃池）；回环入站自动就绪免去每次手勾确认，公开入站兼容模式合并为一步开关；无 HY2 跳跃池时支持弹窗内**一键快捷创建默认池**。

### 5. 实体上下文快捷入口与双内核修复
- 节点详情卡新增当前节点专属快捷入口（**一键搭建 / 一键中转 / GOST 线路**），节点顶部按钮补齐中文标签，并修复纯 sing-box 节点误报 `DANGLING` 的问题。
- 用户详情弹窗内嵌 **「用户专属线路（限速 / HY2 跳跃）」** 卡片，支持直接启停、改限速策略、编辑跳跃端口或一键跳转管理。

## 组件版本

| 组件 | 版本 |
| --- | --- |
| Panel / Backend 镜像 | `ghcr.io/fourgetu/remnawave-backend:custom-v0.2.17` |
| 内嵌 Frontend | `custom-v0.2.17` |
| Node 镜像 | `ghcr.io/fourgetu/remnawave-node:custom-v0.2.15`，保持不变 |

本版仅更新前端交互与发布配置。Backend 业务代码、数据库 schema/migration、Node Contract 与 Node 运行时保持不变；已有 `custom-v0.2.15` 的 Node 无需升级。

## 使用与升级

- 已有安装只更新 Panel 的 `CUSTOM_BACKEND_IMAGE` 至 `ghcr.io/fourgetu/remnawave-backend:custom-v0.2.17`，然后执行 Compose `pull` / `up -d --no-deps --wait remnawave`。
- 更新后请强制刷新浏览器（`Ctrl+F5`）。
- 升级前请务必备份 PostgreSQL 和部署配置。完整操作说明见本 Release 附件 `CUSTOM_DEPLOYMENT.md`。

## 可追溯信息

- Frontend 源码：`5a1302f7eeb4764a8966aecb883dcc03f35779d2`
- Backend 发布配置源码：`a6eeb5c4e3a13903a1e73eb44c0db2436b0b3f5f`
- Node 沿用源码：`89049ca93f172c094abc9ae1c27b914693c47cff`
- Backend 多架构 digest：`sha256:144bf7ff1014b55dacd8bd19afe83d6906f0690b31d99e53bdb5649ad0c0450e`
  - `linux/amd64`：`sha256:591bdf076511d0c2f58baac9fb1ccfea1094661a3f0ddb991037d294bacaba10`
  - `linux/arm64`：`sha256:a6667dd2ef3035a4b40f8e0c09de046a914b4752061a4837df8e5aacf56b5824`
- Node 多架构 digest：`sha256:8c83356b4079780264b2ab7292c4910a279177387875652ec4ddd66e297c99ba`
- Frontend asset SHA256：`c4169f38fca2330ff158d270acb4f40add993371e06eacf5bdff2e9956744f54`

## 验证

- Frontend GitHub Actions（run `47295731547`）：锁定依赖安装、224 项单元测试、TypeScript 类型检查与生产构建全部通过。
- 真实线上环境（`remnawave-custom` + PostgreSQL 18 + Valkey 9 + 双内核节点）部署并实测通过。
- GHCR 双架构镜像（`linux/amd64`、`linux/arm64`）推送并校验 Manifest 与全部 6 项校验器/Schema 内嵌资源完整。

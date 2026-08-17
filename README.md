# 🩷 dsh-pink-token-float

浅粉色 **Token 浮窗** 插件 —— 在 DeepSeek Harness Web GUI 上以悬浮窗实时显示**当前会话的实际 Token 消耗与费用估算**。

## 功能

- **悬浮卡片（浅粉色主题）**：固定在浏览器右上角（可拖拽、可收起为胶囊、可关闭），始终显示在最上层。
- **实际 Token 用量**：读取官方 `tokenUsage` 会话投影（`dsh-token-meter` 由 host 提供），按 缓存未命中输入 / 缓存命中输入 / 输出 / 合计 四类展示，附占比进度条。
- **费用估算**：按 DeepSeek 官方计价（2026-08 现行价）计算 输入 / 缓存 / 输出 分项费用与合计；支持**高峰 / 空闲**计费（北京时间 9–12、14–18 为高峰，单价 ×2），浮窗实时显示当前所处时段徽章。
- **模型识别与定价**：自动识别会话最近一次使用的模型（`deepseek-v4-flash` / `deepseek-v4-pro` / `deepseek-chat` / `deepseek-reasoner`），也可手动选择或自定义单价（元 / 百万 tokens），配置持久化在 localStorage。
- **上下文预估**：显示下一轮预估 tokens 与上下文窗口（来自 `contextPressure` 投影，可用时）。
- **输入框下方常驻胶囊**：`🩷 1.2万tok · ¥0.08`，点击展开/收起浮窗。

## 数据来源

| 数据 | 来源 |
| --- | --- |
| 实际 Token 用量（四桶） | `useProjection('tokenUsage')` — host 的 `@deepseek-ai/dsh-token-meter`（精确、provider 上报） |
| 下一轮预估 / 上下文窗口 | `useProjection('contextPressure')` |
| 模型名 | 会话快照中最近一条 assistant 消息的 `provenance/requestConfig.model` |
| 计价 | DeepSeek 官方价格页（内置默认表，可自定义覆盖） |

## 安装

已在 web profile 安装：

1. 软链：`~/.dsh/profiles/web/node_modules/dsh-pink-token-float` → 本目录
2. patch 行：`~/.dsh/profiles/web/cordis.patch.yml` 已加入 `pink-token-float` 行

之后**刷新 GUI 页面**即可生效（patch watcher 已热应用，无需重启服务）。

### 手动安装（其它环境）

```bash
# 1. 构建产物即本仓库 lib/（无构建步骤，手写 bundle）
# 2. 放入 profile：
ln -s "$(pwd)" ~/.dsh/profiles/web/node_modules/dsh-pink-token-float
# 3. 在 ~/.dsh/profiles/web/cordis.patch.yml 追加：
#   - insert:
#       - id: pink-token-float
#         name: 'dsh-pink-token-float'
# 4. 重启 dsh web 或刷新页面
```

### 卸载

```bash
rm ~/.dsh/profiles/web/node_modules/dsh-pink-token-float
# 并删除 cordis.patch.yml 中的 pink-token-float 行
```

## 结构

```
dsh-pink-token-float/
├── package.json        # dsh.bundle.patch + dsh.client（platform: web）
├── cordis.patch.yml    # 插件行插入
├── lib/
│   ├── index.js        # host 半区（空实现，保证 bundle 行正常挂载）
│   └── client.js       # 浏览器半区：浮窗 + 用量/费用计算（手写 bundle，无需构建）
└── README.md
```

## 说明

- 浮窗挂在 `conversation.composer.dock` 槽位上（会话作用域），因此展示的是**当前活动会话**的用量；切换会话会自动切换数据。
- 费用为估算值（按会话实际 token × 所选模型单价），供参考；精确账单以 DeepSeek 平台为准。
- 峰值时段规则：高峰 = 空闲单价 × 2；空闲时段为其余时间。

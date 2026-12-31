# Innex 插件

[English](README.en.md)

把 Innex 装进你自己的 AI 助手。装好后直接用一句话提需求，例如「找 20 个美国做家庭烘焙的 TikTok 红人，粉丝 1 万到 50 万」，助手调用 Innex 的数据完成。

- **Innex Base**（`innex-base`）：TikTok、YouTube、Instagram、X 红人数据。按类目、国家、粉丝量找红人，找相似红人，看互动率、粉丝增长和帖子表现，取联系邮箱。按次扣 Innex Base 的 Credit，新账号送试用额度。
- **Innex**（`innex`）：以你本人的身份在自己的 Innex 账号里做事，网页里能做的大部分都能做：查博主，查看和修改营销活动、活动名单、我的博主、产品、文件和邮件草稿。也能真实发信，发出后不能撤回。搜索博主和第一次查看博主详情会用到你 Innex 套餐里的额度。

插件 = 远程数据连接 + 一份告诉助手怎么用好它的使用说明（Skill）。第一次用时在浏览器里登录、点「同意」，不用复制任何 Key。

完整图文教程见官网：<https://innexai.ai/zh/help/plugins>

## 安装

每个平台两种方式任选：**复制提示词发给助手**，让它自己装（推荐）；或**复制命令**在终端运行。

### Claude Code

提示词：

```
请阅读 https://innexai.ai/zh/help/plugins-base.md ，按其中「Claude Code」一节为我安装 Innex Base 插件，需要我登录时告诉我怎么做。
```

命令：

```
claude plugin install innex-base --marketplace W2Z-AI/innex-plugins
```

装完在 Claude Code 里输入 `/reload-plugins`，再输入 `/mcp`，选 `innex-base` 登录。

### Codex（终端、IDE 扩展、桌面 App）

提示词：

```
请阅读 https://innexai.ai/zh/help/plugins-base.md ，按其中「Codex」一节为我安装 Innex Base 插件，需要我登录时告诉我怎么做。
```

命令：

```
codex plugin marketplace add W2Z-AI/innex-plugins && codex plugin add innex-base@innex-plugins
```

装完登录：桌面 App 在插件页点连接；终端运行 `codex mcp login innex-base`。然后新开一个对话。Windows PowerShell 5 不认 `&&`，把两段分开运行。

### Grok Build（桌面版和终端版）

提示词：

```
请阅读 https://innexai.ai/zh/help/plugins-base.md ，按其中「Grok Build」一节为我安装 Innex Base 插件，需要我登录时告诉我怎么做。
```

命令：

```
grok plugin install W2Z-AI/innex-plugins#plugins/innex-base --trust
```

装完重开 Grok Build，输入 `/mcps`，选 `innex-base`，按 `i` 登录。

### WorkBuddy

提示词：

```
请阅读 https://innexai.ai/zh/help/plugins-base.md ，按其中「WorkBuddy」一节为我配置 Innex Base，需要我登录时告诉我怎么做。
```

也可以自己装：在插件页添加市场 `W2Z-AI/innex-plugins`，安装 `innex-base`。装完重启 WorkBuddy，到「专家·技能·连接器 → 连接器 → 自定义连接器」，找到 `innex-base` 点「连接」。[图文步骤](https://innexai.ai/zh/help/plugins-base)

### 其他 AI 助手

```
请阅读 https://innexai.ai/zh/help/plugins-base.md ，按其中「其他助手」一节为我安装 Innex Base 插件，需要我登录时告诉我怎么做。
```

## 安装 Innex 插件

做法和上面一样，把插件名 `innex-base` 换成 `innex`，提示词里的 `plugins-base.md` 换成 `plugins-innex.md`、「Innex Base」换成「Innex」。例如：

| 平台 | 命令 |
| --- | --- |
| Claude Code | `claude plugin install innex --marketplace W2Z-AI/innex-plugins` |
| Codex | `codex plugin marketplace add W2Z-AI/innex-plugins && codex plugin add innex@innex-plugins` |
| Grok Build | `grok plugin install W2Z-AI/innex-plugins#plugins/innex --trust` |
| WorkBuddy | 插件页添加市场 `W2Z-AI/innex-plugins`，安装 `innex` |

```
请阅读 https://innexai.ai/zh/help/plugins-innex.md ，按其中「Claude Code」一节为我安装 Innex 插件，需要我登录时告诉我怎么做。
```

登录时在授权页选好允许助手使用的团队，再点「允许」。助手一次只在一个团队里工作；想换到你的另一个团队，让它切换，或者重新登录一次再选。

## 登录

第一次使用时，助手会告诉你在哪里点连接。浏览器打开 Innex Base 的登录页，用邮箱验证码登录（新用户选注册），在「允许 ××× 使用 Innex Base？」页面点「同意」即可。不要把验证码或 Key 发到聊天里。

余额、充值和用量在 <https://base.innexai.ai/billing>。想断开某个助手，在 [API Keys 页](https://base.innexai.ai/api/keys)撤销它对应的「（OAuth 登录）」那一项。

## 常见问题

- **终端连不上 GitHub**：VPN 常常只代理浏览器。让终端也走代理（例如开启 VPN 的增强 / TUN 模式，或在终端里设置 `HTTPS_PROXY`）后再装一次。
- **装完看不到工具**：新开一个对话或重启客户端；Claude Code 里输入 `/reload-plugins`。

## 隐私和条款

使用 Innex 插件即表示你同意 [服务条款](https://innexai.ai/terms)；我们如何处理数据见 [隐私政策](https://innexai.ai/privacy)。

## 许可证

本仓库的清单、使用说明和文档以 [MIT 许可证](LICENSE) 发布。Innex 的名称和标识不在许可范围内；使用 Innex 服务受上面的服务条款约束。

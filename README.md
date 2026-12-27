# 身份验证界面设计

**简体中文** · [English](README.en.md)

面向网站登录、注册、二次验证与账户恢复的界面设计指南。通过一套离线原型，可以检查从填写邮箱到完成验证的每一步，包括返回路径、输入错误、替代验证方式和键盘焦点。

[原型入口](assets/index.html) · [视觉规范](references/visual-system.md) · [流程设计](references/flow-patterns.md) · [身份服务接入](references/integration.md) · [验收清单](references/review-checklist.md)

> **仅用于界面预览。** 请使用虚构邮箱、密码和验证码。示例不会发信、调用设备凭证、创建账户或签发会话。不要把预览页直接部署为登录入口。

## 打开原型

```sh
git clone https://github.com/matin-lauds/auth-interface-design.git
cd auth-interface-design
```

用现代浏览器打开 `assets/index.html`。所有资源都在 [assets/](assets/) 下，无需安装依赖或启动服务器。示例界面为英文，下表沿用页面上的按钮和标题。

| 想检查的流程 | 操作路径 | 预期结果 |
| --- | --- | --- |
| 分步登录 | 输入 `demo@example.test` → Continue → 输入虚构密码 → Sign in | 进入 Additional verification。六位数字输入框允许粘贴和前导零。 |
| 注册 | Create account → 填写两次不同的新密码 → Preview verification | 显示不匹配提示，焦点移至确认框。改为一致后进入 Verify email。 |
| 密码恢复 | Enter password → Forgot password? → Preview code step → Preview reset | 输入示例验证码后出现新密码与确认框。取消可返回登录入口。 |
| 通行密钥 | Other methods → Preview passkey → Preview prompt | 弹出说明对话框。关闭后可以改选其他方式。 |
| 外部身份提供商 | Continue with provider → Preview callback | 模拟回调完成画面，全程停留在本地。 |

在注册页还可以检查条款弹窗。验证码页的 **Resend code (preview)** 只显示反馈。**Preview finished** 表示界面演示结束。切换步骤时，[preview.js](assets/preview.js) 会清空并重建字段。

## 从原型到应用

### 视觉与输入

- [auth.css](assets/auth.css) 通过 `--canvas`、`--surface`、`--accent`、`--focus` 和 `--error` 等变量区分背景、主操作、焦点和错误。接入时将全局样式限定在认证页面，沿用产品品牌和已支持的主题。
- 桌面采用双栏布局。视口宽度 ≤ 720 px 时改为单列并隐藏插图。界面支持减少动态效果、降低透明度和强制颜色模式。
- 保留可见标签。邮箱、当前密码、新密码与验证码分别使用 `username`、`current-password`、`new-password` 和 `one-time-code` 自动填充提示。验证码按文本处理。
- 如果要加入协议确认或敏感操作复核，请按[流程规范](references/flow-patterns.md)配置。原型里的政策内容仅是占位文案。

### 接入真实身份服务

[流程脚本](assets/preview.js) 中的 `states` 描述本地页面顺序。接入时让现有 SDK 或服务端返回的结果决定下一步。

| 环节 | 界面职责 | 身份服务职责 |
| --- | --- | --- |
| 发起登录或注册 | 标记请求进行中，防止重复提交，保留返回入口 | 校验身份标识及注册策略，返回当前允许的方式 |
| 邮箱或动态验证码 | 允许粘贴，提示失效和重发状态 | 绑定用途与会话，校验有效期、尝试次数和一次性使用 |
| 通行密钥或外部登录 | 分别处理取消、失败、重试与替代方法 | 发起并核验真实凭证流程或回调，确认最终会话 |
| 找回账户或敏感操作 | 说明本次操作与后果，提供取消路径 | 核实恢复凭据或近期认证证明，按权限完成操作 |

## 验收

安装 Node.js 后可运行 `node --check assets/preview.js` 检查语法。随后只用键盘完成注册和返回，测试 Esc 关闭弹窗、密码显示切换、验证码粘贴、窄屏及 200% 缩放。真实应用还需覆盖超时、重复提交、回调失败和会话过期。界面走通只能验证展示与交互。

## 在编程助手中使用

[技能入口](SKILL.md) 位于仓库根目录。将 `SKILL.md`、`assets/` 和 `references/` 一起复制到目标项目的 `.agents/skills/auth-interface-design/`。如需跨项目使用，可安装到 `~/.agents/skills/`。下面的示例可直接用于 Codex。

> $auth-interface-design 保留现有登录 SDK，梳理密码恢复和替代验证方式，为网络超时、用户取消和验证码失效补充界面与键盘验收步骤。

## 许可证

[MIT](LICENSE)。版权所有 © 2026 auraliushale-rgb。

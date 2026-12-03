# 商家账号安全 Demo
新设备手机验证码登录授权、设备授权管理、最近半年登录记录。当前版本0.1.0为需求准备阶段，业务交互待下一阶段实现。

## 入口与资料
- [项目准备页](https://loda0130.github.io/merchant-account-security-demo/)（含参考图）
- [完整PRD](specs/PRD.md) · [视觉规范](specs/DESIGN.md) · [开发任务](specs/TASK.md)
- [Codex执行指令](specs/CODEX_PROMPT.md) · [验收清单](specs/CHECKLIST.md)
- [参考图及说明](specs/references/README.md) · [公开检查](specs/PUBLIC_REVIEW.md)
- [模板工作台](docs/template-workbench.html) · [组件库](docs/components.html)

## 模板来源
|项目|值|
|---|---|
|源模板|loda0130/pm-demo-template（未修改）|
|来源分支|main，仅默认分支|
|TEMPLATE_VERSION|1.2.0|
|来源提交|3b150ce369a6d6a3f300617bfd4aeb3eeffb2452|
|提交说明|V1.2.2（与版本文件不同，保留实际值）|
|子仓初始提交|78b8e26d3aeefac694bd8ec8ad1208bc94dc8a7e|
|创建方式|GitHub Use this template，Public|
|Pages|Deploy from a branch → main → /docs|

## 本地运行
在仓库根目录执行：
```sh
python -m http.server 8000 --bind 127.0.0.1 --directory docs
```
macOS可用python3。打开http://127.0.0.1:8000/。无需构建或外部CDN。资源为相对路径，LF换行。
当前首页是准备页；完成下一阶段后应替换为可交互业务入口。模板工作台和组件页仍是模板示例，不能视为账号安全功能完成。

## 开发约束
遵循AGENTS.md和specs。业务CSS/JS留在本仓，不修改母模板。当前图与样本全部虚构，真实短信、登录凭据和生产服务不在本Demo范围。

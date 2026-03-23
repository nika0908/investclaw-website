# InvestClaw Website

## 项目简介
InvestClaw 是面向 PE/VC 机构的 AI 数字员工平台官网，纯静态 HTML，无构建步骤。

## 项目结构

```
investclaw-website/
├── index.html          # 主官网首页（Landing Page）
├── features.html       # 产品能力页
├── pricing.html        # 定价页
├── scenarios.html      # 业务场景页
├── skills.html         # 技能库页
├── trust.html          # 安全合规页
├── member.html         # 成员入口（跳转）
├── member/
│   └── index.html      # 成员门户（历史报告 / 记忆 / 偏好）
└── admin/
    ├── index.html      # 管理员后台（Alpine.js + Arco Vue）
    └── vendor/         # 离线 CDN，禁止修改
```

## 技术栈
- **样式**：Tailwind CSS（CDN，无需构建）
- **字体**：Inter（Google Fonts CDN）
- **Admin 前端**：Alpine.js + Arco Vue（均为离线 vendor，无需 npm）
- **无框架、无构建工具**，直接用浏览器打开 HTML 即可预览

## 后端接口
- **API Base**：`http://182.92.93.33:8100`
- **Admin Token**：`de-admin-2024-xk9f2mq7`（仅 admin 面板使用）
- **生产地址**：`http://182.92.93.33:8100/static/index.html`

## 开发规范
- 样式用 Tailwind class，不要写内联 `style=""`
- 不要动 `admin/vendor/` 下的任何文件（离线 CDN 打包）
- 颜色体系：深蓝底色 `#080C14`，主色调 Indigo `#6366F1`，辅色 Green `#32D583`
- 中文字体回退：`font-family: 'Inter', 'PingFang SC', sans-serif`

## 部署
修改后推到 GitHub，然后手动同步到服务器：
```bash
ssh root@182.92.93.33
rsync -av /本地路径/ /opt/digital-employee/static/
```
或由运营直接在服务器上修改（Claude Code SSH 访问）。

## 协作约定
- `main` 分支 = 生产代码，直接 push，不需要 PR 流程（小团队）
- 改动较大时，开 feature 分支，完成后 merge main

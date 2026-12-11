# Agent Skills 智能体技能

个人使用的智能体技能集。每个技能一个目录，入口是 `SKILL.md`。

## docstyle

技术文档、产品文案与界面文案的写作与审阅规范，分两部分：

- 中文排版与措辞：标点、称呼、中西文留白、术语大小写、界面文案、常见误译词、易错表达
- AI 腔调清除：`references/unslop.md`，中英文都适用

中文正文按中文规则处理。英文文档只套用 AI 腔调部分。

## 安装

全部技能装到全局：

```bash
npx skills add jerryshell/skills -y -g
```

只装 docstyle：

```bash
npx skills add jerryshell/skills/docstyle
```

## 更新

项目级：

```bash
npx skills update
```

全局，`--discover` 会一并安装已跟踪 Git 源中新增的技能：

```bash
npx skills update -g --discover
```

## 相关

- 现代 Web 指南 https://github.com/googlechrome/modern-web-guidance
- Vercel 品牌设计指南 https://vercel.com/design.md
- 界面设计技能 https://github.com/ibelick/ui-skills
- 动效与界面设计技能 https://github.com/emilkowalski/skills
- Agent 自动化浏览器 https://agent-browser.dev
- 任务编排 https://github.com/backnotprop/pstack
- 逆向工程 https://github.com/morluto/rea
- 网络搜索 https://github.com/dondai44423/donsetch

## 许可

MIT，见 `LICENSE.txt`。

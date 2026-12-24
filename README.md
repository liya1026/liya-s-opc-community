# liya's opc

OPC 社区业务试用系统，支持企业发单、OPC 个人/小团队接单、交付验收、开票登记、运营结算、会员等级和社区空间等演示流程。

> GitHub 仓库建议使用 slug：`liya-s-opc`。GitHub 仓库名通常使用字母、数字、连字符或下划线，因此将展示名称写作 **liya's opc**，仓库目录写作 **liya-s-opc**。

## 项目内容

- 订单大厅：发布需求、搜索筛选、接单、收藏和撤销
- OPC 工作台：交付说明、附件、退回修改、历史版本和验收
- 会员中心：注册入驻、会员等级、成长等级和动态服务费规则
- 运营工作台：区域运营、会员管理、订单核对和结算登记
- 社区空间：会议室预定、活动公告和报名
- 本地 D1 数据库及 R2 附件存储配置
- 桌面、移动端和业务流程自动化测试脚本

示例数据仅用于演示，请勿上传真实合同、票据、身份证件或客户资料。

## 本机运行

要求：Node.js 22.13+、npm。

```bash
npm ci
npm run build

# 首次创建本地数据库时执行；已有本地数据库不要重复执行
node --import ./scripts/sites-env.mjs ./node_modules/wrangler/bin/wrangler.js \
  d1 execute DB --local --config dist/server/wrangler.json \
  --persist-to .wrangler/state --file drizzle/0000_yellow_nightcrawler.sql

npm run start
```

打开 `http://127.0.0.1:8787`。本地入口不会连接生产账号，适合演示和开发验证。

## 测试

```bash
OPC_LOCAL=1 node --test tests/business.mjs tests/http.mjs
```

如需浏览器回归测试，先安装 Playwright 浏览器依赖，再执行：

```bash
npm install --no-save --package-lock=false playwright-core@1.66.1
OPC_LOCAL=1 node tests/browser.mjs
```

## 上传到 GitHub

1. 在 GitHub 新建仓库，建议命名为 `liya-s-opc`。
2. 进入本目录并执行：

```bash
git init
git add .
git commit -m "Initial OPC community demo"
git branch -M main
git remote add origin <你的 GitHub 仓库地址>
git push -u origin main
```

3. 不要提交 `.env`、生产密钥、`.wrangler/`、`node_modules/` 或真实业务数据。
4. 如果后续使用站点托管能力，将 `.openai/hosting.json.example` 复制为 `.openai/hosting.json`，再填入你自己的站点项目 ID。

## 说明

这是独立于原集团系统的业务试用版。开票、结算目前是登记流程，不会实际开具发票或执行转账；会员费率、订单和示例企业均为演示数据。

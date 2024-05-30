# 1 文本视频总结插件
## 1.1 参考项目
- [Glarity](https://glarity.app/)
  - 代码开源（React + Typescript）: https://github.com/sparticleinc/chatgpt-google-summary-extension
  - [Update history](https://blog.glarity.app/getting-started/update-history)
- [NoteGPT](https://notegpt.io/)

## 1.2 功能
- **网页文本总结**
- **视频总结（Youtube, Bilibili）**
- 提问
- 选中文本内容进行总结、提问
- 点击总结的内容跳转到视频对应的部分
- 思维导图
- 保存总结的内容（到笔记软件 Notion, Obsidian）或者保存到用户的 workspace。
- 翻译

## 1.3 技术栈
- React
- TypeScript

## 1.4 任务
程治玮
- 使用 React + TypeScript 实现最基本的文本视频总结 Demo 功能，和 Azure OpenAI 对接
  - https://github.com/songquanpeng/one-api
  - https://github.com/alibaba/higress/issues/940
- 研究能否通过统一的代码实现 Chrome, Firefox, Safari, Edge, Opear 的插件开发


## 1.5 资料
- [React & TypeScript Chrome Extension Development](https://www.udemy.com/course/chrome-extension/learn/lecture/25575804)


# 2 后端
参考 https://notegpt.io/

## 2.1 技术栈
- SpringBoot

## 2.2 部署
  - 数据库 [TiDB Cloud](https://tidbcloud.com/), Pay as you go
  - Heroku：参考 [GitHub Integration (Heroku GitHub Deploys)](https://devcenter.heroku.com/articles/github-integration), [Deploying Spring Boot Applications to Heroku](https://devcenter.heroku.com/articles/deploying-spring-boot-apps-to-heroku#creating-a-spring-boot-app)
  - 域名

## 2.3 功能
- 用户认证（手机号，邮箱注册，**微信**，**Google 账户**, Github）
- 支付渠道（支付宝，微信，信用卡，Paypal），可以考虑使用 [stripe](https://stripe.com/en-sg/pricing) 统一支付平台
- 后台管理
  - **用户管理**
  - 用户统计信息
- 用户管理
  - **订阅信息**
  - 邀请码

## 2.4 任务
昊楠
- 先把项目的结构初始化出来
- 相关表结构设计（用户，管理员）
- 用户认证
- 完成后台管理和用户管理基本功能

陈敏
- 支付渠道
- 在 Heroku 上跑通部署流程

程治玮
- 域名: [quicksense.pro](https://console.cloud.tencent.com/domain/all-domain/manage/domain-m7b2tuwq/basicinfo)
- 数据库

# 3 前端

## 3.1 技术栈
- React
- TypeScript

## 3.2 部署
- Vercel：参考 [Create React App on Vercel](https://vercel.com/docs/frameworks/create-react-app)

## 3.3 功能
- **后台管理页面**
- **用户管理页面**
- 首页（内容展示，价格，订阅）
- 使用文档
- Blog

## 3.4 任务
王京
- 完成后台管理页面和用户管理页面，在 Vercel 上跑通部署流程。
- 尽量找现成的基于 react 框架的前端项目进行修改


# 4 代码仓库
- [quicksense](https://github.com/cr7258/quicksense)
- [quicksense-frontend]
- [quicksense-backend](https://github.com/cr7258/quicksense-backend)

# Energy Management Platform

基于 Vue 3 + TypeScript + Vite 构建的能源管理后台系统，面向充电站运营、能源数据看板、站点地图、订单计费和后台权限管理等场景。

## 项目说明

本项目用于前端后台管理系统学习与实践，重点覆盖 Vue 3 组合式开发、路由权限控制、状态管理、接口封装、数据可视化和地图集成等常见业务能力。

## 技术栈

- Vue 3 + TypeScript
- Vite
- Vue Router
- Pinia
- Element Plus
- Tailwind CSS + Less
- Axios
- ECharts
- 高德地图 API
- MockJS
- TinyMCE
- xlsx / file-saver

## 功能模块

- 登录认证：登录页、路由守卫、登录状态校验。
- 数据看板：运营指标展示、快捷入口、收益占比、设备总览等图表。
- 充电站管理：站点监控、营收统计、充电桩管理和站点表单维护。
- 地图管理：集成高德地图，展示站点位置并支持站点信息维护。
- 运营管理：订单列表、订单详情、计费管理等业务页面。
- 告警管理：告警列表、处理流程和多步骤表单。
- 卡券管理：卡券数据维护和表单操作。
- 投建管理：投建业务分类展示和权限访问控制。
- 系统管理：用户/角色相关页面，支持基于角色的页面访问控制。
- 个人中心：个人资料、基础信息维护和表单交互。

## 项目实现

- 使用 Vue Router 配置多级路由，并通过路由守卫控制登录状态和角色访问权限。
- 使用 Pinia 管理用户、站点和标签页状态，实现后台系统常见的多页面切换体验。
- 封装 Axios 请求工具，统一处理接口调用，结合 MockJS 支持前端独立调试。
- 基于 ECharts 封装图表 Hooks，完成能源运营数据、设备状态和收益数据可视化。
- 使用 Element Plus 构建表格、表单、弹窗、分页和多步骤表单等后台管理交互。
- 通过 Vite 路由懒加载拆分页面资源，减少首屏加载压力。

## 目录结构

```text
src
├─ api                  # 接口请求模块
├─ assets               # 静态资源
├─ components           # 公共组件
├─ directives           # 自定义指令
├─ hooks                # 通用 Hooks
├─ layouts              # 页面布局
├─ mock                 # Mock 数据
├─ router               # 路由配置与路由守卫
├─ store                # Pinia 状态管理
├─ types                # TypeScript 类型定义
├─ utils                # 工具函数
└─ views                # 页面模块
```

## 本地运行

安装依赖：

```bash
npm install
```

启动开发环境：

```bash
npm run dev
```

生产构建：

```bash
npm run build
```

本地预览构建结果：

```bash
npm run preview
```

## 环境变量

项目使用 Vite 环境变量，示例：

```env
VITE_API_URL=https://www.demo.com
```

如需接入真实后端，请根据实际环境调整 `.env.development` 和 `.env.production` 中的接口地址。

## 说明

本项目主要用于前端工程化和后台管理系统实践，部分数据通过 MockJS 模拟，地图、图表和业务页面可根据实际接口继续扩展。

# 常用端口速查

一个纯前端的单文件端口查询工具，双击 `index.html` 即可使用，无需安装、无需后端、无任何外部依赖。

## 功能特性

- 🔍 **多维搜索**：端口号（3306）、服务名（mysql）、中文关键词（数据库、缓存、代理）均可命中。
- 🗂️ **分类浏览**：Web 服务、数据库、消息队列、远程访问、邮件、文件传输、网络基础、容器云原生、监控日志、开发常用十大分类。
- 📋 **逐项复制**：详情面板展示端口号、协议、服务名、说明，每项均可一键复制。
- ⭐ **收藏 + 最近使用**：保存在本地（`localStorage port-list-favs` / `port-list-recent`；最近使用上限 24 个）。
- 🌓 **深浅色主题**：一键切换，偏好保存在 `localStorage port-list-theme`。
- 📱 **响应式布局**：桌面端详情面板在右侧，移动端在底部。

## 使用方式

直接用浏览器打开 `index.html` 即可；按 `/` 快速聚焦搜索框，`Esc` 清空搜索或关闭详情。

## 技术说明

- 单一 HTML 文件，原生 HTML / CSS / JavaScript，零依赖、零构建步骤。
- 92 个常用端口数据内嵌为 JS 常量，覆盖 Web、数据库、MQ、K8s、监控等场景。
- 所有解析与渲染均在浏览器本地完成，不上传任何数据。
- 动态渲染一律使用 `createElement` / `textContent`，避免 XSS 注入风险。

## 在线访问

已通过 GitHub Pages 部署，可直接访问：

🔗 **https://blog.wangruofeng007.com/port-list/**

源码仓库：https://github.com/wangruofeng/port-list

## 开源许可

本项目基于 [MIT License](LICENSE) 开源，可自由使用、复制、修改与分发。

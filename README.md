# 数字迎新综合服务 · 珠海科技学院新生入学

《人工智能导论》大作业选题六作品：知识库问答助手“蜜蜜” + AIGC 宣传素材（海报＋10 秒短视频）+ 入学知识闯关小游戏 + 新生问卷。

## 本地运行

```bash
npm start
# 打开 http://localhost:3000
```

纯 Node.js 内置模块，零第三方依赖。

## 部署（Railway）

从 GitHub 仓库部署，启动命令 `npm start`，Railway 会自动注入 `PORT`。
页面为纯静态站（问卷数据只保存在访客自己的浏览器里，不上传服务器），
且已去掉 Google Fonts 等全部外部引用，字体用系统字体，国内网络打开更快。

## 目录

- `index.html` — 完整页面
- `assets/img1.webp` — 吉祥物“蜜蜜”
- `assets/img4.webp` — 迎新海报
- `assets/video.mp4` — 10 秒图生短视频
- `server.js` — 静态文件服务器

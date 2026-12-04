# Internet Protocol History

一个关于互联网核心协议演进的中文资料站，记录从 ARPANET 到 HTTP/3 的关键技术节点、标准化过程与设计取舍。

站点通过 GitHub Pages 发布，入口见仓库主页右侧的 **Website** 链接，或直接访问 `https://yakasuka.github.io/internet-protocol-history/`。

## 内容结构

- `docs/index.html` — 站点首页：时代划分与导览
- `docs/timeline.html` — 编年时间线：协议、RFC 与代表性实现
- `docs/protocols.html` — 专题文章：TCP/IP、DNS、HTTP、TLS、QUIC
- `docs/references.html` — RFC 与官方资料索引

## 本地查看

```bash
python -m http.server 8000 --directory docs
# 打开 http://localhost:8000
```

站点为纯静态 HTML/CSS，无构建步骤、无第三方脚本依赖。

## 目录说明

- `docs/` — GitHub Pages 站点源码
- `.github/legacy/fixtures/` — 早期实验数据归档，不参与站点构建

## 许可

文档内容按 CC BY-SA 4.0 共享；代码与配置按 MIT 许可使用。

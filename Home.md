# Pixiv-Nginx 说明书

## 背景
自2018年8月起，[GFW](https://zh.wikipedia.org/wiki/%E9%98%B2%E7%81%AB%E9%95%BF%E5%9F%8E)封锁升级，包括Pixiv、维基百科在内的常见境外网站，由[DNS污染](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%90%8D%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%BC%93%E5%AD%98%E6%B1%A1%E6%9F%93)升级到基于[SNI](https://zh.wikipedia.org/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%90%8D%E7%A7%B0%E6%8C%87%E7%A4%BA)检测的[RST](https://zh.wikipedia.org/wiki/TCP%E9%87%8D%E7%BD%AE%E6%94%BB%E5%87%BB)。
## 原理
该工具利用常见的Nginx反向代理配置，通过在配置文件中空写 Host 简单达到[域前置](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%89%8D%E7%BD%AE)（Domain fronting）的目的。绕过封锁，理论上支持所有遭SNI RST封锁的网站。
## 使用方法
* [[Windows|使用指南（Windows）]]
* [[Android|使用指南（Android）]]
## [[常见问题]]
## 目前支持的网站
- [X] Pixiv（`*.pixiv.net`）
- [X] 维基百科（`*.wikipedia.org`, `zh.wikiquote.org`）
- [X] Steam社区（`steamcommunity.com`）
- [X] Amazon日本（`*.amazon.co.jp`）
- [X] Nyaa（`*.nyaa.si`）
- [X] ApkMirror（`www.apkmirror.com`）
- [x] E-Hentai（`*.e-hentai.org`, `exhentai.org`）
- [X] MEGA（`mega.nz`）
- [X] OneDrive（`onedrive.live.com`）
- [X] Imgur（`imgur.com`，中国IP用户[无法匿名上传](https://help.imgur.com/hc/en-us/articles/207868493-Blocked-from-Uploading)，需注册使用。）
### [[无法支持的网站]]
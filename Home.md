# Pixiv-Nginx 说明书

## 背景

自2018年8月起，[GFW](https://zh.wikipedia.org/wiki/%E9%98%B2%E7%81%AB%E9%95%BF%E5%9F%8E)封锁升级，包括Pixiv、维基百科在内的常见境外网站，由[DNS污染](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%90%8D%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%BC%93%E5%AD%98%E6%B1%A1%E6%9F%93)升级到基于[SNI](https://zh.wikipedia.org/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%90%8D%E7%A7%B0%E6%8C%87%E7%A4%BA)检测的[RST](https://zh.wikipedia.org/wiki/TCP%E9%87%8D%E7%BD%AE%E6%94%BB%E5%87%BB)，原本通过Hosts文件进行本地域名解析的访问方式在上述网站中失效。

## 原理

本项目使用常见的Nginx反向代理配置修改而来。Nginx反代配置中ClientHello默认不发送SNI，即`proxy_ssl_server_name`[默认为 off](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_server_name)）。大部分网站因兼容不支持SNI的旧版浏览器需要，允许无SNI访问网站，从而绕过封锁。理论上支持所有遭SNI RST封锁的网站。

## 使用方法

| [[Windows\|使用指南（Windows）]] | [[Android\|使用指南（Android）]] |
| --- | --- |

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

### 无法支持的网站

大量使用Cloudflare及Amazon CloudFront的CDN网站必须指定SNI才能访问，因而无法支持。可通过两种方法查询：

#### 方法一：使用OPENSSL命令

`openssl s_client -connect <域名>:443 -noservername -proxy 127.0.0.1:1080`

`openssl s_client -connect <域名>:443 -proxy 127.0.0.1:1080`

比对输出结果，若不一致，则客户端/浏览器必须发送SNI。
> `127.0.0.1:1080`为[Shadowsocks](https://github.com/shadowsocks/shadowsocks-windows)的默认本地端口，若使用其它代理软件如Tor、I2P等请自行修改端口号。

#### 方法二：使用[SSLlabs](https://www.ssllabs.com/ssltest/index.html)进行检测

SSLlabs是用来检测网站SSL加密强度等全方位检测的网站并给予评分，其中一项`Handshake Simulation`检测便是模拟各种设备/浏览器访问网站，包括不支持SNI的设备/浏览器。必须指定SNI的网站会标识：`This site works only in browsers with SNI support`（该网站仅在具有SNI支持的浏览器中可访问）。虽然是笨办法但可读性强。

<details>
<summary><strong>例子</strong></summary>

* `apkmirror.com`（Cloudflare），无需SNI。

![Cloudflare_apkmirror_com](https://user-images.githubusercontent.com/72609717/103658114-b3640d00-4f62-11eb-972a-11dbf192d2d8.png)

* `matters.news`(CloudFront)，必须指定SNI。

![Cloudfront_maters_news](https://user-images.githubusercontent.com/72609717/103658104-b101b300-4f62-11eb-93d7-14d948ebc2ae.png)

</details>
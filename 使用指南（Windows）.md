以下为WINDOWS平台上的教程。

# 前提
首先需下载 Nginx （[下载地址](https://nginx.org/en/download.html)）和 OPENSSL （[下载地址](https://slproweb.com/products/Win32OpenSSL.html)），将其安装目录（必须是**全英文**）设置为系统环境变量。

## 系统环境变量（重要）
右键【我的电脑】→【属性】→【高级系统设置】→【高级】选项卡→【环境变量】，打开后双击【系统变量】中【Path】一栏。

![设置环境变量](https://user-images.githubusercontent.com/72609717/102513407-1577d380-4083-11eb-90f3-f2288fba32ef.png)

将OPENSSL与Nginx**全英文**安装目录加入列表，如图所示：

![编辑环境变量](https://user-images.githubusercontent.com/72609717/102513510-350efc00-4083-11eb-84dc-1dfa791b2bcd.png)

检查：运行CMD输入`nginx -v`和`openssl version`是否有显示。

# 下载
请在[此处](https://github.com/ShioMile/Pixiv-Nginx/releases/latest)下载`Source code (zip)`。然后：
* conf文件夹解压覆盖至Nginx目录。
* 用记事本或其它文本编辑器打开`hosts`文件，将其内容复制粘贴到`C:\Windows\System32\drivers\etc`中的`hosts`文件中。

# 自签证书
目前已删除`/conf/ca`下的旧证书文件，请自行签发证书（防止中间人攻击）。本项目已经准备了一键式自签证书的批处理文件（.bat），大大缩减了输入OPENSSL命令行的效率及时间，也方便了懒得配置openssl conf文件冗长步骤的小白。
## 初次使用
1. 初次使用时，点击`【限初次使用】一键生成根证书和子证书.bat`一键生成`pixiv.net.key`、`pixiv.net.crt`、`rootCA.crt`、`rootCA.key`。

![初次使用者](https://raw.githubusercontent.com/ShioMile/Pixiv-Nginx/master/%E8%87%AA%E7%AD%BE%E8%AF%81%E4%B9%A6%E4%B8%80%E9%94%AE%E5%BC%8F%E6%89%B9%E5%A4%84%E7%90%86%E5%8C%85/%E6%BC%94%E7%A4%BA01%EF%BC%9A%E4%B8%80%E9%94%AE%E7%94%9F%E6%88%90%E8%AF%81%E4%B9%A6.gif)

2. 安装`rootCA.crt`至Windows受信任证书，位置：【控制面板】→【Internet选项】→【内容】选项卡→【证书】→【受信任的根证书列表】→【导入】，**仅导入一次，以后更新无需重复导入。**

![导入根证书forChromium](https://user-images.githubusercontent.com/72609717/102513693-71425c80-4083-11eb-8503-638ad212be2e.png)

> 以上导入根证书设置仅适用于基于Chromium的浏览器（如Chrome、Edge），Firefox不调用系统证书，而自带证书管理器，访问`about:preferences#privacy`→【查看证书】→【证书颁发机构】选项卡，导入证书。

3. `pixiv.net.key`、`pixiv.net.crt`则放入`/conf/ca`文件夹。

4. 双击`Nginx 管理脚本.bat`即可使用（若未设置[##系统环境变量]则报错）。

# 更新
下载更新后，运行`【修改config_childCA.txt后使用】重新签发子证书.bat`，将重新生成的`pixiv.net.crt`（注意**此时无需再复制`pixiv.net.key`**）放入`/conf/ca`文件夹覆盖替换即可。并用文本编辑器打开`hosts`文件，将其内容复制粘贴到`C:\Windows\System32\drivers\etc`中的`hosts`文件中。

## 自定义修改
如果你想添加自己喜欢的域名，例子可以参考[commit f6752fa](https://github.com/ShioMile/Pixiv-Nginx/commit/f6752fa789c5130dfd28b47fab54a8de4b5034b7)。

![自修改域名](https://raw.githubusercontent.com/ShioMile/Pixiv-Nginx/master/%E8%87%AA%E7%AD%BE%E8%AF%81%E4%B9%A6%E4%B8%80%E9%94%AE%E5%BC%8F%E6%89%B9%E5%A4%84%E7%90%86%E5%8C%85/%E6%BC%94%E7%A4%BA02%EF%BC%9A%E6%B7%BB%E5%8A%A0%E5%9F%9F%E5%90%8D.gif)

> 注意修改`config_childCA.txt`时，一级域名的通配符（例如：`*.example.com`）**不会作用于**三级域名（例如：`a.b.example.com`），需再添加二级域名通配符`*.b.example.com`，同理四级或更多级域名亦然。
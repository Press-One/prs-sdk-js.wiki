> #### PRESS.one, 基于区块链的数字内容交易和分发网络

## 主要功能

* DApp 创建、获取以及维护；
* PRESS.one 用户授权和取消授权 DApp；
* 通过授权秘钥对来签名发布文件。

## 使用步骤

* 开发者注册 PRESS.one，获取 keystore。(keystore + 密码 => 私钥)
* 开发者创建 DApp，获取 App publish address。
* 创建新的秘钥对(包括 private key, public key, publish address)。
* PRESS.one 将新创建的秘钥对授权给 DApp 使用。
* 授权成功之后，即可通过新的秘钥对来签名发布文件。

## 指南

具体的每个步骤，都在 `/cases` 目录有实现参考；
所有加密，签名，运算所需要的函数，都在 `/utility.js` 文件中可以找到参考实现。

* [主要算法](/Press-One/Third-Party-APP-SDK/wiki/Algorithmic)
* [API 调用规则](/Press-One/Third-Party-APP-SDK/wiki/Http)
* [API - 创建 App](/Press-One/Third-Party-APP-SDK/wiki/API-Create-App)
* [API - 授权 App](/Press-One/Third-Party-APP-SDK/wiki/API-Auth-App)
* [API - 签名文件](/Press-One/Third-Party-APP-SDK/wiki/API-Sign-File)
* [API - 签名图文混排文件](/Press-One/Third-Party-APP-SDK/wiki/API-Sign-Text-Image)
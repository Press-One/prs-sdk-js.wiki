# API 调用规则

规范使用 GET, DELETE, POST, PUT 方法。
对于 POST 请求，请求主体必须是 JSON 格式，而且 HTTP Header 的 Content-Type 需要设置为 `application/json`。

API 规范使用 HTTP 状态码：

* 200 一切正常。
* 400 参数不合法。
* 401 鉴权不通过。
* 403 无权限访问。
* 404 东西可能已经被删了。
* 409 有东西冲突。
* 500 服务端出错了。

## 鉴权

请求的鉴权是通过 HTTP Header 里面包含的键值对来进行的，/utility.js 文件中有具体的实现方法 `getAuthHeader`，具体参数如下表：

| Key | Value |
| --- | --- |
| X-Po-Auth-Address | 用户 address |
| X-Po-Auth-Msghash | 消息的 hash |
| X-Po-Auth-Sig  | 签名  | 

下面是主要代码：

```

const getAuthHeader = (path, payload, _keystore, password) => {
    const keystore   = JSON.parse(_keystore);
    const address    = keystore.address;
    const privatekey = keythereum.recover(password, keystore);
    const auth       = jsonApiPackage({ path, payload }, address, privatekey);
    return {
        'Content-Type'      : 'application/json',
        'X-Po-Auth-Address' : address,
        'X-Po-Auth-Sig'     : auth.sig,
        'X-Po-Auth-Msghash' : auth.msghash
    };
}
```
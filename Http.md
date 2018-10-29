# API 调用规则

规范使用 GET, DELETE, POST, PUT 方法。

API 规范使用 HTTP 状态码：

* 200 一切正常。
* 400 参数不合法。
* 401 鉴权不通过。
* 403 无权限访问。
* 404 东西可能已经被删了。
* 409 有东西冲突。
* 500 服务端出错了。



### POST 参数格式

对于 POST 请求，请求主体必须是 `JSON` 格式，而且 HTTP Header 的 Content-Type 需要设置为 `application/json`。

格式如下: 

```json
payload: {
    name: 'Test APP Thu Aug 30 2018 23:17:18 GMT+0800 (CST)',
    description: 'This is a testing app.',
    url: 'http://xxxx.com',
    logo: 'http://xxxx.com/logo.png'
}
```



### 鉴权

请求的鉴权是通过数字签名来进行的，将请求的消息加密之后通过 HTTP Header 进行传递，/utility.js 文件中有具体的实现方法 `getAuthHeader`，具体参数如下表：

| Key | Value |
| --- | --- |
| X-Po-Auth-Address | 用户 address |
| X-Po-Auth-Msghash | 消息的 hash |
| X-Po-Auth-Sig  | 签名  |

以下是主要流程：

1. 将请求`path`和`参数`按照指定格式进行组合。
2. 将组合之后的消息，按照指定算法进行排序。
3. 使用 Keccak 对排序后的消息进行 hash。
4. 使用私钥对 hash 签名。

下面是具体实现：

#### 签名

数字签名相关知识请参考[基础知识](/Press-One/Third-Party-APP-SDK/wiki/Base)。

```javascript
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

const jsonApiPackage = (obj, address, privatekey) => {
    const message      = rollObject(obj);
    const signed_obj   = sign( message, privatekey);
    signed_obj.address = address;
    signed_obj.data    = obj;
    return signed_obj;
}

const sign = (message, privatekey) => {
    const msghash = keccak256(message);
    return signByMsghash(msghash, privatekey);
}

const signByMsghash = (msghash, privatekey) => {
    const existingPrivKey =  ec.keyFromPrivate(privatekey , 'hex');
    const signature       = existingPrivKey.sign(msghash);
    const combinedHex     = signature.r.toString(16, 32)
                          + signature.s.toString(16, 32)
                          + signature.recoveryParam.toString();
    return {sig: combinedHex, msghash: msghash};
};
```



#### 指定格式

```json
{
	path: '/apps',
	payload: {
		name: 'Test APP Thu Aug 30 2018 23:17:18 GMT+0800 (CST)',
		description: 'This is a testing app.',
		url: 'http://xxxx.com',
		logo: 'http://xxxx.com/logo.png'
	}
}
```



#### 请求参数排序

为了保证相同请求参数 hash 值的一致性，在 hash 之前，通过 `rawRollObject()` 将请求参数按照 key 的顺序重新排列，具体实现参考`/utility.js`。

```javascript
const rollObject = object => {
  return JSON.stringify(rawRollObject(object || {}));
}

const rawRollObject = object => {
  let result = [];
  switch (Object.prototype.toString.call(object)) {
    case '[object Object]': {
      for (const i in object) {
        if (object.hasOwnProperty(i)) {
          const subVar = {};
          subVar[i] = rawRollObject(object[i]);
          result.push(subVar);
        }
      }
      result = result.sort((x, y) => {
          return Object.keys(x)[0] > Object.keys(y)[0] ? 1 : -1;
      });
      break;
    }
    case '[object Array]':
      for (const i in object) {
        if (object.hasOwnProperty(i)) {
          result.push(rawRollObject(object[i]));
        }
      }
      break;
    case '[object Date]':
      result = object.toISOString();
      break;
    default:
      result = object;
  }
  return result;
}
```

示例：

```json
//排序前
{
	path: '/apps',
	payload: {
		name: 'Test APP Thu Aug 30 2018 23:17:18 GMT+0800 (CST)',
		description: 'This is a testing app.',
		url: 'http://xxxx.com',
		logo: 'http://xxxx.com/logo.png'
	}
}
//排序后
[{"path":"/apps"},{"payload":[{"description":"This is a testing app."},{"logo":"http://xxxx.com/logo.png"},{"name":"Test APP Thu Aug 30 2018 23:17:18 GMT+0800 (CST)"},{"url":"http://xxxx.com"}]}]
```

### 




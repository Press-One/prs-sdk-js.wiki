# 授权

用户注册 PRESS.one 帐号时候，会创建出第一对密钥，我们称之为用户根密钥。
授权 App 是指 PRESS.one 用户可以生成一份新密钥对，授权给 DApp 使用，从而使得 DApp 拥有签名和提交交易，提交合约的能力。
用户可以使用自己的根密钥来授权或吊销第三方密钥。
授权之后的密钥对，和用户在 PRESS 系统内第一对密钥的权限是相同的。唯一的区别在于，它们生成的时间戳不同。

## 创建秘钥对

```
/**
 * 创建新密钥
 */
let keyPair    = utility.createKeyPair({dump: true});
```

## 授权 App

```
/**
 * 创建新密钥，并授权 app，可通过此密钥签名文件，发布信息
 */
describe('auth app', () => {
    it('should return a 200', (done) => {
        const appAdd  = 'c609224f9590e60fae1723ad4d612c2db1a41595';
        const key     = keyPair;
        const payload = {
            appAddress  : appAdd,
            authAddress : key.address,
            authorized  : true,
        };
        const message = utility.rollObject(payload);
        const sign    = utility.signText(message, user.keystore, user.password);
        const data    = {
            payload : payload,
            sig     : sign.sig,
        };
        // const
        global.api.post(
            '/api/apps/authenticate'
        ).send(data).expect(200, done);
    });
});
```

## 取消授权 App

```
/**
 * 取消对 app 的授权，将不能再通过此密钥签名新文件
 */
describe('deauth app', () => {
    it('should return a 200', (done) => {
        const appAdd  = 'c609224f9590e60fae1723ad4d612c2db1a41595';
        const key     = keyPair;
        const payload = {
            appAddress  : appAdd,
            authAddress : key.address,
            authorized  : false,
        };
        const message = utility.rollObject(payload);
        const sign    = utility.signText(message, user.keystore, user.password);
        const data    = {
            payload : payload,
            sig     : sign.sig,
        };
        // const
        global.api.post(
            '/api/apps/deauthenticate'
        ).send(data).expect(200, done);
    });
});
```
# 授权/取消授权 DApp

PRESS.one 用户注册帐号时候，会创建出第一对密钥，我们称之为用户根密钥。用户可以使用根密钥，通过数字签名的方式，授权 DApp 生成一对新秘钥，这对新秘钥由 DApp 保管，这对新秘钥拥有签名和提交交易，提交合约的能力。

授权之后的第三方密钥对，和用户在 PRESS.one 系统内根密钥的权限是相同的。唯一的区别在于，它们生成的时间戳不同。用户可以使用自己的根密钥来授权或吊销第三方密钥。



### 授权 DApp

PRESS.one 用户可以通过此 API 授权 DApp，使 DApp 拥有签名和提交交易，提交合约的能力。

```javascript
POST /api/apps/authenticate

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}

// Body
"data": {
    "payload": {
        "appAddress": "{{DApp 的 Address}}", 
        "authAddress": "{{新秘钥对的 Address}}", 
        "authorized": true
    },
    "sig": "{{签名}}"
}
```



授权流程：

1. PRESS.one 用户使用注册邮箱及密码，通过 [KeyStore API](/Press-One/Third-Party-APP-SDK/wiki/API-Create-App) 获取用户的 Keystore 文件。
2. DApp 生成一对新秘钥。 **秘钥对的创建**可以参考[基础知识](/Press-One/Third-Party-APP-SDK/wiki/Base)。
3. 使用密码解密 Keystore 文件得到私钥。
4. 使用私钥对授权信息进行签名，签名成功即为授权成功。（授权信息包括 DApp address、新秘钥对 address）

对应的 test case 如下:

```javascript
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

返回值

```javascript
{
	errors: [],
	data: {
		appAuthentication: {
			id: 348,
			userAddress: 'ee6ddad145f681fd5bd19eca003c9d204d214471',
			status: 'VERIFIED',
			createdAt: '2018-08-30T14:51:35.000Z',
			updatedAt: '2018-08-30T14:51:35.000Z',
			signature: '3e96140ff98f1b4bad2b33ba507ade18bc4da766249e107ab925887409f52103c30eaae71a52fe1179547d65a7e8cd49bdf069eeb7aba9496614465222458d8f1',
			appAddress: 'c609224f9590e60fae1723ad4d612c2db1a41595',
			authAddress: 'c022f71ebf00fc1ad829d9fe3b60ecafd340b216'
		}
	},
	success: true
}
```



### 取消授权 App

用户可以使用自己的根密钥来吊销第三方密钥。

```javascript
POST /api/apps/deauthenticate

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}

// Body
"data": {
    "payload": {
        "appAddress": "{{DApp 的 Address}}", 
        "authAddress": "{{新秘钥对的 Address}}", 
        "authorized": false
    },
    "sig": "{{签名}}"
}
```

对应的 test case 如下:

```javascript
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

返回值

```javascript
{
	errors: [],
	data: {
		appAuthentication: {
			id: 349,
			userAddress: 'ee6ddad145f681fd5bd19eca003c9d204d214471',
			status: 'CANCELED',
			createdAt: '2018-08-30T14:51:39.000Z',
			updatedAt: '2018-08-30T14:51:39.000Z',
			signature: '6304a3e7324dde4f1525ac8c0d396377333c5d938f1cb4ca589353c0e6f651d0141f65c68be7d861b1a8ade128c1c90b2de97c3d8f07f353130d56d8b38312090',
			appAddress: 'c609224f9590e60fae1723ad4d612c2db1a41595',
			authAddress: 'c022f71ebf00fc1ad829d9fe3b60ecafd340b216'
		}
	},
	success: true
}
```
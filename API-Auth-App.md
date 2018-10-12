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

## 获取 keystore

可以通过 PRESSone 用户的注册邮箱以及密码，获取到用户的 keystore。

```
/**
 * 获取 keyostore
 */
describe('get keystore', function(){
    it('should return a 200 response', function(done) {
        global.api.post(
            '/api/keystore/login'
        ).send({ payload: {
            email        : user.email,
            passwordHash : utility.hashPassword(user.email, user.password),
        } }).set('Accept', 'application/json')
        .expect(200)
        .end(function(err, res){
            res.status.should.equal(200);
            res.body.data.length.should.equal(1);
            done();
        });
    });
});
```

## 授权 App

生成一份新秘钥对，授权给 DApp 使用。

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

返回

```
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

返回

```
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
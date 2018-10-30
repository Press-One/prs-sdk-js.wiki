# DApp 管理



### 创建开发者账号

在 [PRESS.one 官网](https://press.one) 注册账号之后，即可创建属于自己的 DApp。



### 获取 Keystore

用户的 Keystore 文件托管在PRESS.one 上，用户可以通过注册邮箱、密码获取到 Keystore。

```javascript
POST /api/keystore/login

// Body
"payload": {
	"email": "account@press.one", 
	"passwordHash": {{邮箱与密码的 hash 值}}
}
```

对应的 test case 如下:

```javascript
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

const hashPassword = (email, password) =>{
    const msghash = keccak256(password + email);
    return msghash;
}
```

响应

```javascript
{
  "errors": [],
  "data": [
    {
      "id": 110,
      "email": "account@press.one",
      "salt": "a3162b13e4b1f0cb",
      "keystore": "{\"version\":3,\"id\":\"0fcf9ae1-655a-491c-b847-9ef0f5af5a3f\",\"crypto\":{\"ciphertext\":\"15d16ea7534b9ad840f77427ad2e83d01d149ba998254638848d21bbb47d53d2\",\"cipherparams\":{\"iv\":\"08e15700339ea99d19e0873ec2823bc3\"},\"kdf\":\"scrypt\",\"kdfparams\":{\"r\":6,\"p\":1,\"n\":4096,\"dklen\":32,\"salt\":\"9f7fcbc20a23aef8fbaf5f5fce8d057c9f280ef421d3242d04131488a91a5df9\"},\"mac\":\"1b0673a0cc3274b2af54b64a0c2419b78014256d354b015694e6e51057d61743\",\"cipher\":\"aes-128-ctr\"},\"address\":\"ad3347867e70f64baf5d0c388f23b418ca105ca5\"}",
      "createdAt": "2018-06-01T15:34:04.000Z",
      "updatedAt": "2018-06-01T15:34:04.000Z"
    }
  ],
  "success": true
}
```



### 创建 DApp

PRESS.one 使用数字签名进行鉴权，具体使用方法参考 [API 调用规则](/Press-One/Third-Party-APP-SDK/wiki/Http)。

```javascript
POST /api/apps

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}

// Body
"payload": {
	"name": "DApp 名称", 
	"description": "DApp 描述", 
	"url": "https://xxxx.com", 
	"logo": "https://xxxx.com/logo.png"
}
```

对应的 test case 如下:

```javascript
/**
 * 创建第三方 APP
 */
describe('create app', () => {
    it('should return a 200', (done) => {
        const payload = {
            name        : 'Test APP ' + new Date(),
            description : 'This is a testing app.',
            url         : 'http://xxxx.com',
            logo        : 'http://xxxx.com/logo.png',
        };
        global.api.post(
            '/api/apps'
        ).send({payload: payload}).set(
            utility.getAuthHeader('/apps', payload, developer.keystore, developer.password)
        ).end((err, res) => {
            res.status.should.equal(200);
            appAddress = res.body && res.body.data && res.body.data.app && res.body.data.app.address;
            done();
        });
    });
});
```
返回

```javascript
{
	errors: [],
	data: {
		app: {
			ownerAddress: 'ee6ddad145f681fd5bd19eca003c9d204d214471',
			name: 'Test APP Tue Aug 14 2018 17:10:06 GMT+0800 (CST)',
			description: 'This is a testing app.',
			url: 'http://xxxx.com',
			logo: 'http://xxxx.com/logo.png',
			type: 'STANDARD',
			publishKey: '03e408fc9041e4f0ddb48c9342e23908960dda402865fae30b9a2bcd20bffc251a',
			status: 'AVAILABLE',
			createdAt: '2018-08-14T01:10:33.000Z',
			updatedAt: '2018-08-14T01:10:33.000Z',
			privateKey: '0498709db4d83b5934234303f9d45ec0739ecd200eece28a7d50e0b03f14c055',
			address: 'a6273516faecaa33d4913dc9706c81ace99299f3'
		}
	},
	success: true
}
```



### 获取 DApp 详情

创建 App 成功之后，会返回 `App address`，可通过 `address` 来获取 App 详情。

```javascript
GET /api/apps/:appAddress

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}
```

对应的 test case 如下:

```javascript
/**
 * 获取 APP 基本信息
 */
describe('get app information', () => {
    it('should return a 200', (done) => {
        global.api.get(
            '/api/apps/' + appAddress
        ).set(
            utility.getAuthHeader('/apps/' + appAddress, undefined, developer.keystore, developer.password)
        ).set(
            'Accept', 'application/json'
        ).expect(200, done);
    });
});
```

返回值同上



### 更新 DApp

可以通过此 API，更新 DApp 的名称、描述、URL、Logo。

```javascript
POST /api/apps/:appAddress

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}

// Body
"payload": {
	"name": "DApp 名称", 
	"description": "DApp 描述", 
	"url": "https://xxxx.com", 
	"logo": "https://xxxx.com/logo.png"
}
```

对应的 test case 如下:

```javascript
/**
 * 更新 APP 基本信息
 */
describe('update app', () => {
    it('should return a 200', (done) => {
        const payload = {
            name        : 'Test APP ' + new Date(),
            description : 'This is a testing app.',
            url         : 'http://xxxx.com',
            logo        : 'http://xxxx.com/logo.png',
        };
        global.api.post(
            '/api/apps/' + appAddress
        ).send({payload: payload}).set(
            utility.getAuthHeader('/apps/' + appAddress,
            payload, developer.keystore, developer.password)
        ).expect(200, done);
    });
});
```

返回值同上



### 删除 DApp

```javascript
POST /api/apps/:appAddress/delete

//Header
{
    "X-Po-Auth-Address": "{{address}}",
    "X-Po-Auth-Msghash": "{{msghash}}",
    "X-Po-Auth-Sig": "{{sig}}"
}
```



```javascript
/**
 * 删除 APP
 */
describe('delete app', () => {
    it('should return a 200', (done) => {
        const payload = {};
        global.api.post(
            '/api/apps/' + appAddress + '/delete'
        ).send({payload: payload}).set(
            utility.getAuthHeader('/apps/' + appAddress + '/delete',
            payload, developer.keystore, developer.password)
        ).expect(200, done);
    });
});
```

返回值同上

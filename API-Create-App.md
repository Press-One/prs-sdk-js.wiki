# DApp 管理

## 创建 DApp

创建之前，需要开发者注册 PRESS.one 账户，取得 `keystore`。可前往 [PRESS.one 官网](https://press.one)注册。


```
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

```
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

## 获取 App 详情

创建 App 成功之后，会返回 `App address`，可通过 `address` 来获取 App 详情。

```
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

返回

```
{
	errors: [],
	data: {
		app: {
			ownerAddress: '86248535534919506cc130b21a32383cf36c5b6a',
			name: 'Test APP Thu Aug 30 2018 22:49:12 GMT+0800 (CST)',
			description: 'This is a testing app.',
			url: 'http://xxxx.com',
			logo: 'http://xxxx.com/logo.png',
			type: 'STANDARD',
			publishKey: '02589aef4eb8da6ca96d1216bcb59cc4b10f4197f3776dcb10cddae378e075f20b',
			status: 'AVAILABLE',
			createdAt: '2018-08-30T14:50:03.000Z',
			updatedAt: '2018-08-30T14:50:03.000Z',
			privateKey: '0505022bab1381b20b7d77be00333e638471a0495119d5de4b0ca0ca846ab501',
			address: '4cd9aaf827b0a846a62e8ec04bcc75523daa5ca5'
		}
	},
	success: true
}
```

## 更新 App

```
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

## 删除 App

```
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

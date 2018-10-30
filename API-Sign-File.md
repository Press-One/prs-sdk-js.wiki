# 签名发布单个文件

### 签名发布文本文件

```
/**
 * 签名文本文件
 */
describe('sign file', () => {
    it('should return a 200 response', function(done) {
        const content = fs.readFileSync(url, 'utf-8');
        const sign = utility.signFileViaKey(content, user.privateKey);
        global.api.post(
            '/api/filesign'
        ).field(
            'sig',         sign.sig
        ).field(
            'address',     user.address
        ).field(
            'title',       'testing title'
        ).field(
            'source',      'Google'
        ).field(
            'originUrl',   'https://www.google.com'
        ).attach(
            'file',        url
        ).set('Accept', 'application/json').end((err, res) => {
            console.log(res.body);
            res.status.should.equal(200);
            msghash = res.body.block.msghash;
            done();
        });
        this.timeout(1000 * 200);
    });
});
```

返回

```
{
	cache: {
		msghash: 'ef3b597a308df740f90a5a7b3d76da1488cf18eec6dfb5c5ec8a2becabf06bd2',
		title: 'testing title',
		description: 'ef3b597a308df740f90a5a7b3d76da1488cf18eec6dfb5c5ec8a2becabf06bd2',
		originUrl: 'https://www.google.com/',
		cacheUrl: 'https://storage.googleapis.com/pressone/ef/3b/ef3b597a308df740f90a5a7b3d76da1488cf18eec6dfb5c5ec8a2becabf06bd2.png',
		mimeType: 'image/png',
		createdAt: '2018-08-26T13:34:05.000Z',
		source: 'Google',
		projectId: null,
		rewardAmount: '0.000000000000000000000000000000',
		rewardCount: 0,
		category: ''
	},
	block: {
		createdAt: '2018-08-26T13:34:05.000Z',
		address: 'ee6ddad145f681fd5bd19eca003c9d204d214471',
		rId: '47c0223d352029457cab7ea939a5f37fb5f7d4490a2cf9dac16b0a2b2be1fd3f',
		msghash: 'ef3b597a308df740f90a5a7b3d76da1488cf18eec6dfb5c5ec8a2becabf06bd2',
		sig: '34d608d51933be1a7b73637503666bf4a69746818c542d1c84fbcd961d383d9ae800c62a207ab4e4efbf89c2a49a41c388c047ed5eb39b3424c476b3e287167e0',
		service: 'p1s',
		uuid: 'ef/3b/ef3b597a308df740f90a5a7b3d76da1488cf18eec6dfb5c5ec8a2becabf06bd2.png',
		ver: 2
	}
}
```

### 签名发布图片文件

```
/**
 * 签名图片文件
 */
describe('sign image', () => {
    it('should return a 200 response', function(done) {
        const content = fs.readFileSync(url2);
        const sign = utility.signImage(content, user.privateKey);
        global.api.post(
            '/api/filesign'
        ).field(
            'sig',         sign.sig
        ).field(
            'address',     user.address
        ).field(
            'title',       'testing title'
        ).field(
            'source',      'Google'
        ).field(
            'originUrl',   'https://www.google.com'
        ).attach(
            'file',        url2
        ).set('Accept', 'application/json').end((err, res) => {
            console.log(res.body);
            res.status.should.equal(200);
            msghash = res.body.block.msghash;
            done();
        });
        this.timeout(1000 * 200);
    });
});

```

### 获取f签名文件

```
/**
 * 获取签名文件的基本信息
 */
describe('get signed file', () => {
    it('should return a 200 response', (done) => {
        global.api.get(
            `/api/filesign/${msghash}`
        )
        .expect(200, done);
    });
});
```
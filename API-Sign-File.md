# 签名发布单个文件

### 签名发布文本文件

签名发布文本文件流程：

1. 对文本内容进行 `Base64` 编码。
2. 使用 `keccak256` 对 Base64 后的内容进行散列计算。
3. 使用授权过的私钥对散列值进行数字签名。
4. 通过 `HTTP POST` 将签名信息、文件相关数据上传。

```javascript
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

const signFileViaKey = (content, privatekey) => {
    const base64str = getBase64str(content);
    return sign(base64str, privatekey);
}

const sign = (message, privatekey) => {
    const msghash = keccak256(message);
    return signByMsghash(msghash, privatekey);
}
```

返回

```javascript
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

以上返回信息中，`block` 为 PRS 链上存储的数据，`cache` 为缓存的文件信息，包括了文件地址、文件类型等。



### 签名发布图片文件

签名发布图片文件流程：

1. 使用 `keccak256` 对图片进行散列计算，得到散列值。
2. 使用授权过的私钥对散列值进行数字签名。
3. 通过 `HTTP POST` 将签名信息、文件相关数据上传。

```javascript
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

const signImage = (file, privatekey) => {
    const msghash = jsSha3.keccak256.update(file).toString('hex');
    return signByMsghash(msghash, privatekey);
 };
```



### 获取签名文件

`msghash` 是签名的唯一标识，通过它可以获取到对应的签名文件。

```javascript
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
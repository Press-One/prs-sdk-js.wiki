# 签名图文混排文件

在文章中，现在会有两种类型的图片：

1. 外链图片
2. 签名图片

**外链图片**

无需特别处理，直接显示。格式为：`![引用图片](https://www.2cto.com/uploadfile/Collfiles/20161223/20161223101638336.jpg)`

**签名图片**

格式为：`![test](prs://file?rId=338ef6d80d39ba3f24f944e38ee8826168640a4cf01ad6976ed7fe23fd518072)`。
其中，`prs://file?rId=xxx` 是我们图片的协议。rId 表示这个图片在链上对应的 id。这个协议是通用的，可以用来表示任何格式的数字内容，将来还可以表示音频、视频等等。
前端在展示图文混排文档时，需要从文档中获取所有的协议，并且提取出 rId，然后根据 rId 获取图片的原链接，最终把协议替换成原链接。

### 签名图文混排文件

```javascript
/**
 * 签名图文混排文件
 */
describe('sign file contains prs image', () => {
    it('should return a 200 response', function(done) {
        let tempFile3 = `../${String(Date.now())}.md`;
        let url3      = path.join(__dirname, tempFile3);
        let imageText =  String(Date.now()) + '\n' + `![test](prs://file?rId=${imageRid})`
        fs.writeFileSync(url3, imageText, 'utf-8');
        
        const content = fs.readFileSync(url3, 'utf-8');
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
            'file',        url3
        ).set('Accept', 'application/json').end((err, res) => {
            console.log(res.body);
            res.status.should.equal(200);
            msghash = res.body.block.msghash;
            done();
        });
        this.timeout(1000 * 200);
    });
});

/**
 * 获取签名文件的基本信息
 */
describe('get file by rId', () => {
    it('should return a 200 response', (done) => {
        let rIds = [imageRid];
        global.api.get(
            `/api/block/txes?rIds=${rIds.join(',')}`
        )
        .end((err, res) => {
            let tx = JSON.parse(res.body.data.txes[0].data)
            let uuid = tx.uuid;
            let fileUrl = `${global.fileHost}/${uuid}`
            console.log(fileUrl);
            res.status.should.equal(200);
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
		txes: [{
			id: 1829,
			data: '{"msghash":"3672d5afaa1816b5a1ddfcdaeed1ec60113e531008271eca4b8c06d4d88ced2b","sig":"3fe1b6673ad670c57972d68c1cd7124fa004972b0b19f808a1dc2b239b02d949bffb883608e98575bf343f9127b39e435fb90edb7f4d58473f52a511e6cf67df0","address":"ee6ddad145f681fd5bd19eca003c9d204d214471","service":"p1s","uuid":"36/72/3672d5afaa1816b5a1ddfcdaeed1ec60113e531008271eca4b8c06d4d88ced2b.png","ver":2}',
			createdAt: '2018-08-30T15:00:52.000Z',
			address: 'ee6ddad145f681fd5bd19eca003c9d204d214471',
			rId: 'a8d10e7aa69972240197462343cb28f5791f1e2570035dd3881baee55eec479f',
			msghash: '3672d5afaa1816b5a1ddfcdaeed1ec60113e531008271eca4b8c06d4d88ced2b',
			version: '2'
		}]
	},
	success: true
}
```


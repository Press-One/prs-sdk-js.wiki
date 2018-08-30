# 主要算法

所有加密，签名，运算所需要的函数，都在 `/utility.js` 文件中可以找到参考实现。

1. 对 keystore 文件的处理：PRESS.one 使用的 keystore 格式是  [eth 标准格式](https://theethereum.wiki/w/index.php/Accounts,_Addresses,_Public_And_Private_Keys,_And_Tokens#UTC_JSON_Keystore_File ), 在javascript里面使用的是开源库 [keythereum](https://github.com/ethereumjs/keythereum)。
2. 对椭圆曲线加密解密的处理：PRESS.one 使用 secp256k1 椭圆曲线算法，在javascript里面使用的是开源库 [elliptic](https://github.com/indutny/elliptic)。
3. 对内容hash算法： Keccak-256 SHA3 algorithm。 在javascript里面使用的是开源库 [js-sha3](https://github.com/emn178/js-sha3)。

## 创建秘钥对

秘钥对的创建主要分为 3 个步骤，在 `/utility.js` 文件中有具体实现 `createKeyPair()`，下面是提取出的主要代码：

```
// 1. 创建随机私钥。
privateKey = crypto.randomBytes(32)

// 2. 通过椭圆曲线签名算法，推导出公钥。
secp256k1.publicKeyCreate(privateKey)

// 3. 从公钥经过 Keccak 单向散列函数推导出地址。
let convertKey = secp256k1.publicKeyConvert(publishKey, false).slice(1);
let publishAdd = ethUtil.pubToAddress(convertKey);

```

## recover private key

拥有 keystore 以及 password，即可获取到对应的 private key。

```
const privatekey = keythereum.recover(password, keystore);
```

## 签名

秘钥对的创建主要分为 3 个步骤，在 `/utility.js` 文件中有具体实现 `signText()`，下面是提取出的主要代码：

```
// 1. 通过 keystore 和 password 得到 private key。
const privatekey = keythereum.recover(password, JSON.parse(keystore));

// 2. 根据所需签名的内容，通过 keccak256 单向散列函数计算出 msghash。
const msghash = keccak256(message);

// 3. 使用 privateKey 签名此hash。
const signature       = existingPrivKey.sign(msghash);
const combinedHex     = signature.r.toString(16, 32) + signature.s.toString(16, 32) + signature.recoveryParam.toString();
return {sig: combinedHex, msghash: msghash};

```

## rawRollObject

为了保证相同请求参数 hash 值的一致性，在 hash 之前，通过`rawRollObject()`将请求参数按照顺序重新排列，具体实现参考`/utility.js`。

示例
```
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

转换为

```
[{"path":"/apps"},{"payload":[{"description":"This is a testing app."},{"logo":"http://xxxx.com/logo.png"},{"name":"Test APP Thu Aug 30 2018 23:17:18 GMT+0800 (CST)"},{"url":"http://xxxx.com"}]}]
```
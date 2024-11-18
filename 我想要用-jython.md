# 写在前边

相较于 http 的方式，jython 中的四个 hook 是在 burp proxy 模块流量流转的线程中运行的，它会有以下好处：

1. 项目封装了一些常用的加解密算法，你可以在 hook 脚本中调用，而不用自己去写
2. 假设有一个网站的加密密钥是动态的，在 http 中你需要先抓到加密密钥，然后修改服务端代码，启动，再解密，而由于 jython 可以利用线程上下文的优势，你可以在 hookRequestToBurp 标记，在 hookResponseToClient 拿到密钥修改全局变量，不需要手动修改

但万物皆有两面性，jython 方式有好处的同时，也有弊端：

1. 项目内置的请求、响应、加解密工具类等对你来说都是黑盒，你必须对这些以及 jython 本身比较熟悉
2. jython 本质上是一种跨语言的解决方案，你可能会踩到跨语言的坑，你必须有思考的能力以及一点点剖析并解决问题的耐心

> 本项目关于 jython 的设计理念是让你以其作为粘合剂，调用项目内置的工具类完成加解密，再更新请求 or 响应对象，其不是作为一个正常的 python 环境让你可以引入第三方包处理。如果你认为自己实现更好理解一些，可以使用 http 的 hook 方式。
>
> 决定使用该方式的话，请先确认自己不是用的 orcale jdk 启动的 burp，[为什么不能用 orcale JDK or JRE 启动 Burp](https://github.com/outlaws-bai/Galaxy/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E8%83%BD%E7%94%A8-orcale-JDK-or-JRE-%E5%90%AF%E5%8A%A8-Burp)
> 
> 请在Burp的Java environment(Settings -> Extensions)配置一个文件夹，并将 jython-standalone-xxx.jar 放在该文件夹。[Download](https://www.jython.org/download)

# 在 jython 中打印日志

```python
log.info("request: {}", request)
```

# 示例拆解

我们以靶场中的aes+rsa为例。启用方式见 https://github.com/outlaws-bai/GalaxyDemo

首先，我们看一下这一项的加解密代码：

![j](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730222750886.png)

逻辑如下：

1. 生成一个随机的32位密钥。
2. 使用该随机密钥，通过 `aes-ecb` 加密原始请求的json。
3. 使用公钥1通过 `rsa` 加密随机密钥。
4. 生成新的json并发送请求。
5. 获取响应后，先用私钥2，通过 `rsa` 解密响应json中的key。
6. 使用解密出的key，通过 `aes-ecb` 解密出原始的json。

![image-20240730223200709](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730223200709.png)

很明显，我们想要hook这个加解密逻辑，hook脚本的逻辑应该如下。

**hookRequestToBurp**：

1. 获取被加密的数据、被加密的`aes-ecb`密钥。
2. 使用私钥1，通过内置的  `rsa`  解密函数，解密出被加密的 `aes-ecb` 密钥。
3. 通过内置的 `aes`  解密函数，解密出被加密的原始数据。
4. 更新请求对象。

> 截图中的代码使用 java 写的，原理相似，不再复述

![image-20240730224247534](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730224247534.png)

**hookRequestToServer**：

1. 获取被 `hookRequestToBurp` 解密的数据。
2. 用写死的32位密钥，将1中的数据进行 `aes-ecb` 加密。（这里服务端没做随机密钥检查，所以可以写死）
3. 使用公钥1，通过内置的 `rsa` 加密函数，加密这个32位的密钥。
4. 更新请求对象。

![image-20240730224718564](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730224718564.png)

**hookResponseToBurp**：同  `hookRequestToBurp` ， 只是步骤2中的私钥1替换位私钥2。

![image-20240730230929689](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730230929689.png)

**hookResponseToClient**：同 `hookRequestToServer`，只是步骤3中的公钥1替换位公钥2。

![image-20240730231316189](https://raw.githubusercontent.com/outlaws-bai/picture/main/image-20240730231316189.png)

最终效果如图，该示例为内置的 `AesRsa`

![hook](https://raw.githubusercontent.com/outlaws-bai/picture/main/img/hook.gif)

# 项目内置对象、工具类简介

> 推荐点击链接阅读代码，也可以在代码编辑器中输入指定按键查看可用函数。

## 对象

### Request

> HTTP请求。 [Request.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/models/Request.java)

获取/修改请求方法

```java
request.getMethod() -> String
```

```java
request.setMethod(String method) -> void
```

获取/修改请求路径

```java
request.getPath() -> String
```

```java
request.setPath(String path) -> void
```

获取/修改Query参数

```java
request.getQuery() -> Query extends Map<String, List<String>>
```

```java
request.setQuery(Query query) -> void
```

获取/修改请求头

```java
request.getHeaders() -> Headers extends Map<String, List<String>>
```

```java
request.setHeaders(Headers headers) -> void
```

获取/修改响应体

```java
request.getContent() -> byte[]
request.getBody() -> String
```

```java
request.setContent(byte[] content) -> void
request.setBody(String body) -> void
```

### Response

> HTTP响应。 [Response.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/models/Response.java)

获取/修改状态码

```java
response.getStatusCode() -> int
```

```java
response.setStatusCode(int statusCode) -> void
```

获取/修改响应头

```java
response.getHeaders() -> Headers extends Map<String, List<String>>
```

```java
response.setHeaders(Headers headers) -> void
```

获取/修改响应体

```java
response.getContent() -> byte[]
response.getBody() -> String
```

```java
response.setContent(byte[] content) -> void
response.setBody(String body) -> void
```

### Headers/Query

> 请求头或者Query对象，均继承自Map\<String, List\<String\>\>。

获取value

```java
headers.get("Host") -> List<String>
headers.getFirst("Host") -> String
```

修改value

```java
// {"Host": ["www.baidu.com"]}
headers.add("Host", "192.168.1.4") => {"Host": ["www.baidu.com", "192.168.1.4"]}
headers.put("Host", "192.168.1.4") => {"Host": ["192.168.1.4"]}
headers.remove("Host") => {}
```

## 工具类

### CodeUtil

> hex、base64编码工具类。[CodeUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/CodeUtil.java)

base64

```java
CodeUtil.b64decode(String data) -> byte[]
CodeUtil.b64encode(byte[] data) -> byte[]
CodeUtil.b64encodeToString(byte[] data) -> String
```

hex

```java
CodeUtil.hexDecode(String data) -> byte[]
CodeUtil.hexEncode(byte[] data) -> byte[]
CodeUtil.hexEncodeToString(byte[] data) -> String
```

### FactorUtil

> 因子工具类。[FactorUtil](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/FactorUtil.java)

生成uuid

```java
FactorUtil.uuid()
```

生成随机字符串

```java
FactorUtil.randomString(int length)
```

获取当前时间

```java
FactorUtil.currentDate()
```

### JsonUtil

> json解析工具类。[JsonUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/JsonUtil.java)

json字符串转Map或者说dict

```java
JsonUtil.jsonStrToMap(String jsonStr) -> Map<?, ?>
```

json字符串转List

```java
JsonUtil.jsonStrToList(String jsonStr) -> List<?>
```

对象转json字符串

```java
JsonUtil.toJsonStr(Object obj) -> String
```

### CryptoUtil

> 加解密工具类。[CryptoUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/CryptoUtil.java)
>
> 项目中加解密使用java中的bouncycastle，具体的transformation可查询官方文档

AES加密/解密

```java
CryptoUtil.aesEncrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

```java
CryptoUtil.aesDecrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

RSA加密/解密

```java
CryptoUtil.rsaEncrypt(byte[] data, byte[] publicKey) -> byte[]
```

```java
CryptoUtil.rsaDecrypt(byte[] data, byte[] privateKey) -> byte[]
```

SM2加密/解密

```java
CryptoUtil.sm2Encrypt(String mode, byte[] data, byte[] publicKey) -> byte[]
```

```java
CryptoUtil.sm2Decrypt(String mode, byte[] data, byte[] privateKey) -> byte[]
```

SM4加密/解密

```java
CryptoUtil.sm4Encrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

```java
CryptoUtil.sm4Decrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

### HashUtil

> hash计算工具类。[HashUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/HashUtil.java)
>
> 项目中hash计算使用java中的bouncycastle，具体的algorithm可查询官方文档

```java
HashUtil.calc(String algorithm, byte[] data) -> byte[]
HashUtil.calcToHex(String algorithm, byte[] data) -> String
HashUtil.calcToBase64(String algorithm, byte[] data) -> String
```

### MacUtil

> mac计算工具类。[MacUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/MacUtil.java)
>
> 项目中mac计算使用java中的bouncycastle，具体的algorithm可查询官方文档

```java
MacUtil.calc(String algorithm, byte[] data, byte[] secret) -> byte[]
MacUtil.calcToHex(String algorithm, byte[] data, byte[] secret) -> String
MacUtil.calcToBase64(String algorithm, byte[] data, byte[] secret) -> String
```

### SignUtil

> 数字签名工具类。[SignUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/SignUtil.java)
>
> 项目中mac计算使用java中的bouncycastle，具体的algorithm可查询官方文档

```java
SignUtil.sign(String algorithm, byte[] data, byte[] privateKey) -> byte[]
SignUtil.signToHex(String algorithm, byte[] data, byte[] privateKey) -> String
SignUtil.signToBase64(String algorithm, byte[] data, byte[] privateKey) -> String
```
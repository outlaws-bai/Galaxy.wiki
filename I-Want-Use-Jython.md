# Write it in front

Compared to the http approach, the four hooks in jython run within the threads of the Burp Proxy module traffic flow, which has the following benefits：

1. The project encapsulates some commonly used encryption and decryption algorithms. You can call them in hook scripts instead of writing them yourself.
2. Assuming that the encryption key of a website is dynamic, in HTTP, you need to first capture the encryption key, then modify the server code, start, and decrypt it. However, because jython can take advantage of thread context, you can mark it in hookRequestToBurp and obtain the key in hookResponseToClient to modify the global variable without manually modifying it.

But everything has two sides, and the jython approach has both advantages and disadvantages：

1. The built-in request, response, encryption and decryption tool classes in the project are all black boxes to you, and you must be familiar with these and jython itself.
2. Jython is essentially a cross language solution, and you may fall into a cross language trap. You must have the ability to think critically and the patience to analyze and solve problems.

> If you decide to use this method, please first confirm that you are not using the Orcale JDK or JRE to start the Burp.
> 
> Please configure a folder in Burp's Java environment (Settings -> Extensions) and place jython-standalone-xxx.jar in that folder

# logging

```python
log.info("request: {}", request)
```

# Introduction to Built in Objects and Tool Classes in the Project.

> It is recommended to click on the link to read the code, or you can enter the specified key in the code editor to view the available functions.

## Data Objects

### Request

> HTTP Request。 [Request.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/models/Request.java)

```java
request.getMethod() -> String
```

```java
request.setMethod(String method) -> void
```

```java
request.getPath() -> String
```

```java
request.setPath(String path) -> void
```

```java
request.getQuery() -> Query extends Map<String, List<String>>
```

```java
request.setQuery(Query query) -> void
```

```java
request.getHeaders() -> Headers extends Map<String, List<String>>
```

```java
request.setHeaders(Headers headers) -> void
```

```java
request.getContent() -> byte[]
request.getBody() -> String
```

```java
request.setContent(byte[] content) -> void
request.setBody(String body) -> void
```

### Response

> HTTP Response。 [Response.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/models/Response.java)

```java
response.getStatusCode() -> int
```

```java
response.setStatusCode(int statusCode) -> void
```

```java
response.getHeaders() -> Headers extends Map<String, List<String>>
```

```java
response.setHeaders(Headers headers) -> void
```

```java
response.getContent() -> byte[]
response.getBody() -> String
```

```java
response.setContent(byte[] content) -> void
response.setContent(String body) -> void
```

### Headers/Query

> Map\<String, List\<String\>\>。

```java
headers.get("Host") -> List<String>
headers.getFirst("Host") -> String
```

```java
// {"Host": ["www.baidu.com"]}
headers.add("Host", "192.168.1.4") => {"Host": ["www.baidu.com", "192.168.1.4"]}
headers.put("Host", "192.168.1.4") => {"Host": ["192.168.1.4"]}
headers.remove("Host") => {}
```

## Utils

### CodeUtil

> hex、base64。[CodeUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/CodeUtil.java)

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

> factor util。[FactorUtil](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/FactorUtil.java)

uuid

```java
FactorUtil.uuid()
```

```java
FactorUtil.randomString(int length)
```

```java
FactorUtil.currentDate()
```

### JsonUtil

> json parser。[JsonUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/JsonUtil.java)

```java
JsonUtil.jsonStrToMap(String jsonStr) -> Map<?, ?>
```

```java
JsonUtil.jsonStrToList(String jsonStr) -> List<?>
```

```java
JsonUtil.toJsonStr(Object obj) -> String
```

### CryptoUtil

> [CryptoUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/CryptoUtil.java)
>
> The encryption and decryption in the project use Bouncy Castle in Java. The specific transformation can be found in the official documentation.

AES

```java
CryptoUtil.aesEncrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

```java
CryptoUtil.aesDecrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

RSA

```java
CryptoUtil.rsaEncrypt(byte[] data, byte[] publicKey) -> byte[]
```

```java
CryptoUtil.rsaDecrypt(byte[] data, byte[] privateKey) -> byte[]
```

SM2

```java
CryptoUtil.sm2Encrypt(String mode, byte[] data, byte[] publicKey) -> byte[]
```

```java
CryptoUtil.sm2Decrypt(String mode, byte[] data, byte[] privateKey) -> byte[]
```

SM4

```java
CryptoUtil.sm4Encrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

```java
CryptoUtil.sm4Decrypt(String transformation, byte[] data, byte[] secret, Map<String, Object> params) -> byte[]
```

### HashUtil

> [HashUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/HashUtil.java)

```java
HashUtil.calc(String algorithm, byte[] data) -> byte[]
HashUtil.calcToHex(String algorithm, byte[] data) -> String
HashUtil.calcToBase64(String algorithm, byte[] data) -> String
```

### MacUtil

> [MacUtil.java](https://github1s.com/outlaws-bai/Galaxy/blob/main/src/main/java/org/m2sec/core/utils/MacUtil.java)

```java
MacUtil.calc(String algorithm, byte[] data, byte[] secret) -> byte[]
MacUtil.calcToHex(String algorithm, byte[] data, byte[] secret) -> String
MacUtil.calcToBase64(String algorithm, byte[] data, byte[] secret) -> String
```

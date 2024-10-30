首先，本项目使用 bouncycastle 加解密，而在 java 中进行加解密，通常是三方库作为 provider 添加到 JCE 中使用，可以简单理解为 JCE 提供了一组接口，通过统一且简便的方式去调用三方加解密库。

在 orcale JDK/JRE 中，如果要将 bouncycastle 添加到 JCE 中，jar 包必须被签名，而 burp 的 jar 包没有被签名，这就导致添加失败，无法使用bouncycastle提供的加解密能力，通常表现出的问题是 PKCS7Padding 不支持，国密算法无法使用。

而像 openjdk，aws jdk，Burp 自带 jre 等均移除了该限制，因此更推荐以这些作为启动 Burp 的java 环境。

aws jdk download：https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html
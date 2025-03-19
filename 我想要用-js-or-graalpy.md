js 和 graalpy 是因为不同的跨语言方案最终都踩到了不同的坑，作者不想浪费太多的时间在这些上，因此仅保留了兼容性稍好的 jython 和更易理解的 http，这两种方式（js、graalpy）作为彩蛋保留在源码中，如果你认为这些比较好用，并且有做好踩坑的准备、更有思考的能力以及一点点剖析并解决问题的耐心，你可以修改 build.gradle -> optionalHooker 自行打包使用，但此类 issue 作者不解决

**已知问题**

- graaljs 在处理中文 byte[], 中文字符串存在问题
- graaljs 不支持多线程同时使用，这会导致使用 intruder 不能用多线程 以及 同时多个请求通过 burp 代理会解密失败

其余想说的和 [我想要用 jython](https://github.com/outlaws-bai/Galaxy/wiki/%E6%88%91%E6%83%B3%E8%A6%81%E7%94%A8-jython) 中的内容相同，不再复述，祝好。
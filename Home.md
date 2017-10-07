学习《spring cloud 微服务实战》笔记
到http://start.spring.io/ 生成hello world代码,将org.springframework.boot版本号改成1.3.7.RELEASE

### 通过application-{profile}.properties来区分开发、测试、生产环境,比如
application-dev.properties、application-test.properties、application-prod.properties
####java -jar xxx.jar --spring.profiles.active=test|dev|prod 启动不同的环境配置

### 页面请求404
需要开启或者在配置文件中配置**SpringMVC** 能够进行**http**请求的访问
```java
@EnableWebMvc
@Configuration
```
### 找不到bean异常
Swagger-more 1.0.0 ~ 1.0.1-SNAPSHOT 中自定义Controller 接收请求的时候直接按类名获取bean
1.0.2-SNAPSHOT后改为扩展mvc的方式来实现调用
### 用户公共组件
实现各个服务无状态
### 1.  注册和登陆
web、app的业务客户端直接访问用户服务接口
### 2.  web端token校验
web前端加密不安全，暂时不开放ticket方式
### 3.  app端ticket校验
app端通过ndk方式，支持token增强加密
### 4.  token目前是七天过期
当时觉得token七天过期后，用refreshToken刷新token（续长）,后来发现这种做法适合对外开放登陆功能api的做法,参考业界的oauth2.0标准
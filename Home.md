### 用户公共组件
实现各个服务无状态
### 1.  注册和登陆
web、app的业务客户端直接访问用户服务接口
### 2.  web端token校验
web前端加密不安全，暂时不开放ticket方式
### 3.  app端ticket校验
app端通过ndk方式，支持token增强加密
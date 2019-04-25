### 2.0.7.RC1

- ApiBoot Mybatis Enhance
  - 重构Mybatis Enhance 数据持久化框架
  - 提供动态查询、更新、删除数据
  - 提供方法命名规则查询、统计、删除、更新

### 2.0.6.RC1 正在撸码中~

- ApiBoot Resource Load
  - 集成mybatis-pageable分页插件完成分页对象的资源自动化加载
  - 抽离资源字段赋值为接口定义，可完成自定义返回格式的资源字段赋值
- ApiBoot Code Builder
  - Code Builder 代码自动生成Maven插件初版发布
- ApiBoot Request RateLimiter
  - 接口限流初版发布
- ApiBoot Mybatis Enhance
  - Mybatis增强ORM初版发布

### 2.0.5.RELEASE

- 推送服务集成
  - 极光推送组件(全平台、安卓平台、IOS线上、线下平台)
- ApiBoot Resource Load
  - 添加资源Redis缓存支持
  - 添加资源内存缓存支持
  - 资源自动添加
  - 资源自动更新
  - 资源自动删除
  - 读取资源、业务字段时添加支持表达式方式

### 2.0.4.RELEASE

- SpringBoot 版本升级
  - 升级SpringBoot版本为2.1.4.RELEASE
- ApiBoot Security Oauth
  - 添加自定义resourceId属性配置
  - 修改Oauth2资源拦截路径为数组，可配置多个使用","隔开
  - 添加自定义开启http basic属性配置
  - 添加自定义开启csrf属性配置
  - 添加AssessDenied异常处理支持
  - 添加AuthenticationEntryPoint认证端点异常处理支持
- ApiBoot Http converter
  - 提供Decimal精度、小数位数处理ValueFilter
  - 提供隐藏字符串ValueFilter
  - 修复#3
- ApiBoot Alibaba OSS
  - 上传、下载进度条方法提供
  - 分片上传方法提供
- ApiBoot Resource Load
  - 初版发布
  - 提供资源与业务完全分离

### 2.0.3.RELEASE

- ApiBoot Security Oauth
  - 修改Spring Security内存/Jdbc整合方式
  - 修改Oauth2内存/Jdbc整合方式
- ApiBoot DataSource Switch
  - 初版发布

### 2.0.2.RELEASE

- ApiBoot Quartz
  - 初版发布

### 2.0.1.RELEASE

- ApiBoot Security Oauth
  - 初版发布
  - 整合Jwt格式化令牌
  - 内存方式集成
  - jdbc方式集成
- ApiBoot Swagger
  - 初版发布
- ApiBoot Http Converter
  - 初版发布
- ApiBoot Alibaba OSS
  - 初版发布
- ApiBoot Alibaba SMS
  - 初版发布
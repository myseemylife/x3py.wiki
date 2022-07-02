### x3manager功能解析

本模块主要提供 加载模块,注册模块,发布订阅,创建接口请求代理和中介等服务.

### CManager

CManager继承了CPlugins,CWorkPath
CPlugins实现了IPlugins和IRegister接口
CWorkPath实现了IAppWorkPath接口

Iplugins 提供加载模块相关功能
IRegister 保存模块间发布订阅信息和已注册模块的信息

### X3USE_INTERFACE_ENTRY的使用
CManager继承了现有的实现类CPlugins CWorkPath,
继续使用X3DEFINE_INTERFACE_ENTRY的话无法获取到相关接口类的信息,这里框架提供了X3USE_INTERFACE_ENTRY,
通过调用实现类XX::_queryObject来查询相关接口信息
### Day4 编写Model

#### 1.常识

在www文件下编写Model.py文件

#### 2.操作

（1）定义3个表，User表，Blog表，和Comment表

```
class User(Model):
class Blog(Model):
class Comment(Model):
```

（2）初始化数据库表

在www文件下编辑一个.sql文件，命名为schema.sql

在cmd命令行里进入mysql文件下bin文件下。执行

```
mysql -u root -ptest123<d:ETCyouhui\www\schema.sql
```

则自动在Mysql数据库里创建ETCyouhui库，在库里创建User表，Blog表，和Comment表，并定义好字段。

（3）编写数据访问代码

定义user为

```
  u = User(name='Test', email='test@example.com', passwd='1234567890', image='about:blank')
```

### Day5 编写Web框架

#### 1.原因

因为aiohttp比较低级，所以要重新封装一个web框架。

建立了三个文件，

（1）apis.py（定义JSON API）

（2）coroweb.py（放web框架）

（3）handlers.py（处理URL函数）

（4）修改app.py文件

#### 2.步骤

##### 2.1定义@get() 和 @post()。在www文件夹下，建立coroweb.py文件。

>一个函数通过`@get()`的装饰就附带了URL信息。

##### 2.2定义RequestHandler。在coroweb.py文件里编写。

（1）定义RequestHandler()

> 用`RequestHandler()`来封装一个URL处理函数
>
> RequestHandler()目的就是从URL函数中分析其需要接收的参数，从`request`中获取必要的参数，调用URL函数，然后把结果转换为`web.Response`对象，这样，就完全符合`aiohttp`框架的要求。

（2）编写`add_route`函数，用于注册一个URL处理函数

（3）编写`add_routes`函数，把多次的add_route()注册的调用变成自动扫描

##### 2.3在文件`app.py`中加入`middleware`、`jinja2`模板和自注册的支持

###### 2.3.1  定义`inint_jinja2`

###### 2.3.2  定义 middleware

制作拦截器middleware，在app.py文件里。URL在被某个函数处理前，要经过一系列的middleware的处理。

> middleware可以改变URL的输入、输出，甚至可以决定不继续处理而直接返回。middleware的用处就在于把通用的功能从每个URL处理函数中拿出来，集中放到一个地方。

middleware包括定义

（1）`logger_factory()`:记录URL日志

（2）`data_factory()`

（3）`response_factory()`:把返回值转换为`web.Response`对象再返回，以保证满足`aiohttp`的要求。

（4）`datetime_filter()`
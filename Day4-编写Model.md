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


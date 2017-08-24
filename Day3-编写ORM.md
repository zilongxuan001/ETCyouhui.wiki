### Day3 编写ORM

#### 1.常识

> ORM，即[**Object Relational Mapping**](https://baike.baidu.com/item/ORM)，意思是对象关系映射，把数据表的行与相应的对象建立关联，互相转换，把关系数据库的表结构映射到对象上。
>
> ORM，用来把对象模型表示的对象映射到基于S Q L 的关系模型数据库结构中去。这样，我们在具体的操作实体对象的时候，就不需要再去和复杂的 SQ L 语句打交道，只需简单的操作实体对象的属性和方法。

#### 2.操作

> 在Web App中，包括用户信息、发布的日志、评论等数据，都存在SQL中。
>
> 利用ORM，封装和数据库关联的函数，比如SELECT，INSERT，UPDATE 和DELETE。

（1）创建连接池，`def create_pool(loop, **kw):`

（2）创建select函数，执行SELECT语句，`def select(sql, args, size=None):`

（3）创建execute函数，执行INSERT，UPDATE，DELETE语句，`def execute(sql, args):`

（4）编写ORM。

- 首先从调用者角度设计，定义一个和数据库表users关联的User对象。`class User(Model):`


（5）定义Model类，方便ORM映射。

（6）定义Field类，和各种子类，StringField，BooleanField，IntegerField，FloatField，TextField

（7）定义ModelMetaclass类，让Model的子类读取映射信息。

（8）在Model类中定义class 方法，让子类调用class方法，

```
@classmethod
async def find(cls,pk):
		代码块
```

（9）在Model类中添加实例方法，可以让子类调用

```
 async def save(self):
    	代码块
 
 async def update(self):
        代码块
 
 async def remove(self):
 		代码块        
```

（10）在Model中，定义sql的查找方法

```
@classmethod
async  def findALL(cls, where =None, args= None, **kw):
		代码块
@classmethod
async def findNumber(cls, selectField, where=None, args=None):
		代码块
```
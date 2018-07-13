# 运行Jmeter时，响应数据中文乱码问题

修改jmeter.properties中的`sampleresult.default.encoding`，文件位置：JMETER_HOME\bin\

```
#sampleresult.default.encoding=ISO-8859-1
改为
sampleresult.default.encoding=UTF-8
```

# When running Jmeter, the response data Chinese garbled problem

Modify `sampleresult.default.encoding` in jmeter.properties, file location: JMETER_HOME\bin\

```
#sampleresult.default.encoding=ISO-8859-1
Change to
sampleresult.default.encoding=UTF-8
```

# 空参使用案例

## 如果参数类型是基础类型或基础类型的包装类
* paramType: 必须填写，基础类型名称 或 包装类完全名（含包名）
* paramValue: 填写`null`或`NULL`或不填写值(空)，不要填写 `""`（`""`表示后端接收到双引号字符串并非空串），例如下图：

![](https://ningyu1.github.io/site/img/jmeter-plugins-dubbo/11.png)

## 如果参数类型为复杂类型，例如`Map`、`List`、自定义`JavaBean`
* paramType: 必须填写，类完全名（含包名）
* paramValue: 必须是合法的json格式数据，需要掌握json知识，比如说集合、数组、map这些使用什么json格式体现，json格式在线验证可以使用工具[bejson](https://www.bejson.com/)
* paramValue: 填写`null`或`NULL`或不填写值(空)，不要填写 `""`（`""`表示后端接收到双引号字符串并非空串）
* paramValue: 填写`{}`表示new一个空对象所有属性都为空
* 如果只想给对象中的某几个属性传值其余属性不传值，参考下面示例：
    * 示例：对象中分别有三个属性 `attr1`、`attr2`、`attr3`
        * paramValue: 填写`{"attr1":"val1"}` 表示对象中`attr1`属性值为`val1`，其余两个属性`attr2`和`attr3`的值均为`null`
* paramValue: 填写`{"attr1":"null"}`表示后端接收到非`null`参数对象，对象中`attr1`属性值是一个`"null"`字符串，并不是`null`引用
* paramValue: 填写`{"attr1":""}`表示后端接收到非`null`参数对象，对象中`attr1`属性值是一个空字符串
* paramValue: 填写`{"attr1":}`这是一个错误的json格式，表示后端接收到`null`引用
* paramValue: 填写`[]`表示集合、数组类的参数

# 复杂参数使用案例

参数示例类

`io.githun.ningyu.MyClassVo`
```
package io.githun.ningyu;
import java.io.Serializable;
public class MyClassVo implements Serializable {
    private static final long serialVersionUID = 2833248590539596892L;
    private String name;
    public void setName(String name) {
        this.name= name;
    }
    public String getName() {
        return name;
    }
}
```
`io.githun.ningyu.RequestVo<T>`
```
package io.githun.ningyu;
import java.io.Serializable;
public class RequestVo<T> implements Serializable {
    private static final long serialVersionUID = -5111447619170259174L;
    private T items = null;
    public RequestVo(T items) {
        super();
        this.items = items;
    }
    public T getItems() {
        return items;
    }
    public void setItems(T items) {
        this.items = items;
    }
}
```

泛型参数示例

* 参数类型为：`io.githun.ningyu.MyClassVo`
    * paramType: `io.githun.ningyu.MyClassVo`
    * paramValue: `{"name":"123456"}`

* 参数类型为：`io.githun.ningyu.MyClassVo[]`
    * paramType: `io.githun.ningyu.MyClassVo[]`
    * paramValue: `[{"name":"123456"}]`

* 参数类型为：`io.githun.ningyu.RequestVo<MyClassVo>`
    * paramType: `io.githun.ningyu.RequestVo`
    * paramValue: `{"items": {"class": "io.githun.ningyu.MyClassVo","name": "123456"}}`

* 参数类型为：`io.githun.ningyu.RequestVo<MyClassVo>[]`
    * paramType: `io.githun.ningyu.RequestVo[]`
    * paramValue: `[{"items": {"class": "io.githun.ningyu.MyClassVo","name": "123456"}}]`

* 参数类型为：`java.util.List<MyClassVo>`
    * paramType: `java.util.List`
    * paramValue: `[{"class": "io.githun.ningyu.MyClassVo","name":"123456"}]`

* 参数类型为：`java.util.List<MyClassVo>[]`
    * paramType: `java.util.List[]`
    * paramValue: `[[{"class": "io.githun.ningyu.MyClassVo","name":"123456"}]]`

* 参数类型为：`java.util.Map<String, MyClassVo>`
    * paramType: `java.util.Map`
    * paramValue: `{"key":{"class": "io.githun.ningyu.MyClassVo","name":"123456"}}`

* 参数类型为：`java.util.Map<String, MyClassVo>[]`
    * paramType: `java.util.Map[]`
    * paramValue: `[{"key":{"class": "io.githun.ningyu.MyClassVo","name":"123456"}}]`
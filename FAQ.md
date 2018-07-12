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

当有参数我们需要传入空时可参照此示例
* paramType必须传入，例如下图：
* paramValue传入null或NULL或空串

![](https://ningyu1.github.io/site/img/jmeter-plugins-dubbo/11.png)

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
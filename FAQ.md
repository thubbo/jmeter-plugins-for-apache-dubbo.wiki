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

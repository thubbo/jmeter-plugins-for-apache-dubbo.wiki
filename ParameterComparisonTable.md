# Parameter Comparison Table

|Java类型|paramType|paramValue|
|:------|:--------|:---------|
|int|int|1|
|int[]|int[]|[1, 2]|
|double|double|1.2|
|double[]|double[]|[1.2, 1.3]|
|short|short|1|
|short[]|short[]|[1, 2]|
|float|float|1.2|
|float[]|float[]|[1.2, 1.3]|
|long|long|1|
|long[]|long[]|[1, 2]|
|byte|byte|字节|
|byte[]|byte[]|字节|
|boolean|boolean|true <br> false|
|boolean[]|boolean[]|[true, false]|
|char|char|A，如果字符过长取值为："STR".charAt(0)|
|char[]|char[]|[A, B]|
|java.lang.String|java.lang.String <br> String <br> string |"foo" <br> foo |
|java.lang.String[]|java.lang.String[] <br> String[] <br> string[]|["foo1", "foo2"]|
|java.lang.Integer|java.lang.Integer <br> Integer <br> integer|1|
|java.lang.Integer[]|java.lang.Integer[] <br> Integer[] <br> integer[]|[1, 2]|
|java.lang.Double|java.lang.Double <br> Double|1.2|
|java.lang.Double[]|java.lang.Double[] <br> Double[]|[1.2, 1.3]|
|java.lang.Short|java.lang.Short <br> Short|1|
|java.lang.Short[]|java.lang.Short[] <br> Short[]|[1, 2]|
|java.lang.Long|java.lang.Long <br> Long|1|
|java.lang.Long[]|java.lang.Long[] <br> Long[]|[1, 2]|
|java.lang.Float|java.lang.Float <br> Float|1.2|
|java.lang.Float[]|java.lang.Float[] <br> Float[]|[1.2, 1.3]|
|java.lang.Byte|java.lang.Byte <br> Byte|字节|
|java.lang.Byte[]|java.lang.Byte[] <br> Byte[]|字节|
|java.lang.Boolean|java.lang.Boolean <br> Boolean|true <br> false|
|java.lang.Boolean[]|java.lang.Boolean[] <br> Boolean[]|[true, false]|
|JavaBean|com.your.package.BeanName|{"att1":"foo","att2":"foo2"}|
|JavaBean[]|com.your.package.BeanName|[{"att1":"foo"}, {"att1":"foo2"}]|
|java.util.Map以及子类|java.util.Map以及子类|{"att1":"foo","att2":"foo2"}|
|java.util.Map&#60;String,JavaBean> |java.util.Map|{"keyName":{"att1":"foo"}}|
|java.util.HashMap&#60;Object,Object>|java.util.HashMap|{"keyName":{"att1":"foo"}}|
|java.util.Collection以及子类|java.util.Collection以及子类|["a","b"]|
|java.util.List&#60;String>|java.util.List|["a", "b"]|
|java.util.List&#60;JavaBean>|java.util.List|[{"att1":"foo1"}, {"att1":"foo2"}]|
|java.util.List&#60;Map&#60;Object, JavaBean>>|java.util.List|[{"keyName1":{"att1":"foo1"}}, {"keyName2":{"att1":"foo1"}}]|
|java.util.List&#60;Long>|java.util.List|[1, 2, 3]|
|java.util.ArrayList&#60;Object>|java.util.ArrayList|["foo" , 1, true]|

<span style="color:blue">*ps. paramValue可使用jmeter函数，例如：{"att1":"foo-${__RandomString(5,12345,ids)}"}*</span>
在JSON格式的字符串与Lua数据类型之间的转换的方法。

*****

> ## 文档

> ### JSON.parse(str)

    将JSON格式的字符串转换为Lua数据类型。
    如果参数str不是合法的JSON格式的字符串，将返回nil。
    params:
      str: （string）要转换的字符串。
    示例：
      local str = '{"id":10, "name":"cyf"}';
      local out = JSON.parse(str);
      local name = out.name; => 'cyf'

> ### JSON.string(data) | JSON.tostring(data)

    将Lua数据类型转为JSON格式的字符串。
    params:
        data: 要转换的Lua数据
    示例：
      local data = { id = 10, name = 'cyf' };
      local out = JSON.string(data); => '{"id":10, "name":"cyf"}'


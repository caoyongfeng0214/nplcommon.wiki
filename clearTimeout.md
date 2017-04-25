全局方法。

清除定时器。

**clearTimeout(timer)**

参数：

**timer** ：_timer_ 。需要被清除的定时器。

返回值：

无。

示例：

    local timer = setTimeout(function()
        print('hello');
    end, 5000);

    setTimeout(function()
        clearTimeout(timer); -- 上一个定时器在5秒后会打印 'hello'，但这个定时器在1秒后清除了上一个定时器，因此上一个定时器不会打印 'hello'
    end, 1000);



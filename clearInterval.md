全局方法。

清除无限循环定时器。

**clearInterval(timer)**

参数：

**timer** ：_timer_ 。需要被清除的无限循环定时器。

返回值：

无。

示例：

    local timer = setInterval(function()
        print('hello');
    end, 1000);
    
    -- 上面的语句会每隔1秒打印 'hello' ，
    -- 但由于下面的语句在5秒后清除了上面的无限循环定时器，所以在5秒后上面的语句将不会再打印 'hello' 。
    
    setTimeout(function()
        clearInterval(timer);
    end, 5000);



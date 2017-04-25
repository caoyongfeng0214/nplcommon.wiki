全局方法。

无限循环的定时器。每间隔一段指定的时间执行指定的方法。

**setInterval(fn, milliseconds, obj)**

参数：

**fn** : _function_ 。等待指定时间后所执行的方法。不可为 nil 。

**milliseconds** : _number_ 。可选。需等待的时间，单位为毫秒。默认为0。若设为0，表示立即执行。

**obj** : _table_ 。可选。若有参数需要传递给要执行的方法，可通过此参数传递。

返回值：

一个 timer 对象。

示例一：

    setInterval(function()
        print('hello'); -- 每隔一秒钟会执行此语句
    end, 1000);

示例二：

    setInterval(function(timer)  -- 每次执行此 function 时，此 function 都会接收到一个参数，是一个 timer 对象
        print(timer.delta);     -- 距离上次执行的时间间隔，一个数字
        print(timer.lastTick);  -- 最后执行时间，一个数字
    end, 1000);

示例三：

    local obj = { id = 10 };
    setInterval(function(timer, params)  -- 接收到的第二个参数即为 setInterval 的第三个参数
        print(params.id);  -- 这里输出 10
    end, 1000, obj);  -- 将变量 obj 作为 setInterval 的第三个参数传递



全局方法。

定时器。等待一定时间后执行。定时执行。

**setTimout(fn, milliseconds, obj)**

参数：

**fn** : _function_ 。等待指定时间后所执行的方法。不可为 nil 。

**milliseconds** : _number_ 。可选。需等待的时间，单位为毫秒。默认为0。若设为0，表示立即执行。

**obj** : _table_ 。可选。若有参数需要传递给要执行的方法，可通过此参数传递。

返回值：

一个 timer 对象。

示例一：

    setTimeout(function()
        print('hello'); -- 在等待一秒钟后会执行此语句
    end, 1000);

示例二：

    setTimeout(function(timer)  -- 等待一秒后所执行的 function 会接收到一个参数，是一个 timer 对象
        print(timer.delta);     -- 距离上次执行的时间间隔，一个数字
        print(timer.lastTick);  -- 最后执行时间，一个数字
    end, 1000);

示例三：

    local obj = { id = 10 };
    setTimeout(function(timer, params)  -- 接收到的第二个参数即为 setTimeout 的第三个参数
        print(params.id);  -- 这里输出 10
    end, 1000, obj);  -- 将变量 obj 作为 setTimeout 的第三个参数传递




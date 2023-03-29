* `OnDraw()`
* `OnScriptLoad()`
* `OnScriptUnload()`
* `OnKeyEvent(key, state)`

![image](https://user-images.githubusercontent.com/69794183/228635982-f7ecbda4-2613-4573-8cc7-ccfb88a58746.png)

> * `[EN] If "false" is returned, the key will not be sent (noly works if state == 1)`
> * `[RU] Если вернуть "false", клавиша не будет отправлена (работает только, если state == 1)`

* `OnMouseWheelEvent(weight_delta, h_delta)`
> * `[EN] If "false" is returned, the event will not be sent`
> * `[RU] Если вернуть "false", ивент не будет отправлен`
* `OnDraw()`
* `OnScriptLoad()`
* `OnScriptUnload()`
* `OnKeyEvent(key, state)`

![image](https://user-images.githubusercontent.com/69794183/228632662-6c6e92e2-6e40-4e6b-be11-e5985d9515ff.png)
> * `[EN] If "false" is returned, the key will not be sent (noly works if state == 1)`
> * `[RU] Если вернуть "false", клавиша не будет отправлена (работает только, если state == 1)`

* `OnMouseWheelEvent(weight_delta, h_delta)`
> * `[EN] If "false" is returned, the event will not be sent`
> * `[RU] Если вернуть "false", ивент не будет отправлен`
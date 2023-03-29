Renderer.
* `GetScreenSize()`
![image](https://user-images.githubusercontent.com/69794183/228515973-e7e563ec-5bd0-4c33-a4dc-3a5fd12a5e44.png)

* `CalcTextSize(text, font_size)`
![image](https://user-images.githubusercontent.com/69794183/228516575-c0f44689-bf47-4b4a-83fc-dcaef78c74c3.png)

* `DrawFilledRect(x, y, w, h, color, rounding, life_time, imgui_draw_flag)`
![image](https://user-images.githubusercontent.com/69794183/228517280-be7fb801-6e0d-47ec-9ed4-ae1c9d2858a5.png)

* `DrawRect(x, y, w, h, color, rounding, thickness, life_time, imgui_draw_flag)`
![image](https://user-images.githubusercontent.com/69794183/228517685-39153966-95b4-4e78-a273-5a7f94473a91.png)

* `DrawFilledRect(x, y, w, h, color1, color2, color3, color4, rounding, life_time, imgui_draw_flag)`
![image](https://user-images.githubusercontent.com/69794183/228518174-959209bf-e96b-4780-93a3-05f8ad2bec53.png)

* `DrawImage(picture_name, x, y, w, h, color1, color2, color3, color4, rounding, life_time, imgui_draw_flag)` `Formats: only .svg/.png etc`
![image](https://user-images.githubusercontent.com/69794183/228526680-ddb5f698-bae0-4264-a292-79b469e58b1d.png)

* `Path: loader path + images + picture_name with extension`
![image](https://user-images.githubusercontent.com/69794183/228527080-6c5eb5b0-fa25-4280-b64d-f5124be52ddd.png)

* `DrawText(x, y, font_size, color, text, time)`
![image](https://user-images.githubusercontent.com/69794183/228529033-8bcfea43-0856-4020-8abf-883fbc60d8a5.png)

* `DrawTextCentered(x, y, font_size, color, text, time)`
![image](https://user-images.githubusercontent.com/69794183/228529984-a550b89f-458c-4226-a3b5-cd014c14cb6f.png)

* `DrawTextInRect(x, y, w, h, font_size, color, text, time)`
![image](https://user-images.githubusercontent.com/69794183/228530341-d3d502c9-c1eb-4294-b929-8a963f484f7f.png)
* > `[EN] Will draw centrally in the area of the given rect`
* > `[RU] Будет рисовать централизованно в области заданной рамки`


* `Vector GetScreenSize()`
* `Vector CalcTextSize(text, font)`
* `void DrawFilledRect(x, y, w, h, color, rounding, draw_time, flag)`
* `void DrawRect(x, y, w, h, color, rounding, thickness, draw_time, flag)`
* `void DrawFilledRectMultiColor(x, y, w, h, color1, color2, color3, color4, rounding, draw_time, flag)`
* `void DrawImage(path, x, y, w, h, color, rounding, draw_time, flag)`
* `void DrawText(x, y, color, text, draw_time)`
* `void DrawTextCentered(x, y, fontsize, color, text, font, draw_time)`
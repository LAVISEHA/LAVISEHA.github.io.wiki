Original Theme logo: 
<img width="1031" alt="image" src="https://user-images.githubusercontent.com/7307817/165739717-c20059dc-cfe8-47d3-8bc6-29dcfae667d4.png">
--------------------------------
Example of an updated logo: 
<img width="1005" alt="image" src="https://user-images.githubusercontent.com/7307817/165739776-21d9339a-a065-443a-ac39-a90607c690c9.png">

--------------------------------
To update the logo:

1. Go to the [Github repository](https://github.com/LAVISEHA/LAVISEHA.github.io).

2. Upload the image you want into the `_images` folder.

3. Open `_config.yml`. Here is the link to [_config.yml](https://github.com/LAVISEHA/LAVISEHA.github.io/blob/gh-pages/_config.yml).

4. Click on the pencil to start editing. <img width="358" alt="image" src="https://user-images.githubusercontent.com/7307817/165524990-b89a1ff5-3cd2-4508-9964-a529e9adefed.png">. 
`
5. Update the image in two places, `mobile:` and `desktop:`. For example: `mobile: "images/laviseha_logo.png"` and `desktop: "images/laviseha_logo.png"`. In most cases, you will use the same logo for both mobile and desktop.

<img width="238" alt="image" src="https://user-images.githubusercontent.com/7307817/165740534-d4f52804-1583-4d11-b686-202718714c2d.png">

5. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I updated the image to the group portrait"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">

> Note: This website resizes to support viewing on big screens (like desktops) and small screens (like mobile phones). If you want your logo to show up differently on the two different platforms, use too different images. If the image is not sized correctly on mobile, you can change the `mobile_height` and `mobile_width`. If the image is not sized correctly on desktop, you can change the `desktop_height` and `desktop_width`.
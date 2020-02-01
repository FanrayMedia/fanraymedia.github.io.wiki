Site Navigation helps your visitors find your content. This is done by drag-droping __Navs__ to one or more **Menus** defined in your **theme**. Futhermore, you can decide which Nav to show as your **Site Home**.

![Site Navigation](https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/navigation/navigation.png "Site Navigation")

**Navs** are navigatible elements, they include

- Parent Pages
- Apps
- Blog Categories
- Custom Links

**Site Home** is the root of your site.

**Menus** are define in `theme.json`, for example

```javascript
"menus": [
    {
      "id": "menu1",
      "name": "Main Menu",
      "description": "The top navigation menu"
    }
  ],
```

The theme designer decides how many menus her theme should have and where to place them.

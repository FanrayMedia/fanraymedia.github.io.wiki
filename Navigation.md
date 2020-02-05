Site Navigation helps visitors navigate your site content. The navigation is created by drag and drop **Navs** to **Menus** defined in the **[Theme Manifest](/docs/theme#Theme%20Manifest%20File)**. The **Site Home** can be set to any Navs.

![Site Navigation](https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/navigation/navigation.png "Site Navigation")

**Navs** are navigatible elements, they include

- Parent Pages
- Apps
- Blog Categories
- Custom Links

**Site Home** is the root of your site.

**Menus** are define in the `theme.json` (see [Theme Manifest](/docs/theme#Theme%20Manifest%20File)), for example

```json
"menus": [
    {
      "id": "menu1",
      "name": "Main Menu",
      "description": "The top navigation menu"
    }
  ],
```

The theme designer decides how many menus her theme should have and where to place them.

⚠️ When you delete or revert back to draft of a published page that is shown on the navigation menu, it will be automatically removed from the menu. Once you publish the page again you have to manually add it back. Similarly when you delete a blog category that is shown on the navigation menu, it will be automatically removed from the menu.

<span class="prev">[[Media Gallery]]</span>
<span class="next">[[RSS]]</span>
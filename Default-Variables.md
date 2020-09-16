# Viewing Default Variables

When you first open the Slate theme file in your code editor, you should see something along the lines of this:

![Default Variables](https://i.imgur.com/EVwxBqk.png)

These are variables. Variables tell the theme's source code what value to use in a specific scenario. To change a variable, simply insert another valid value followed by `;` to close it off. Save your theme file and the theme will update with your changes.

For example, here I will change `--accent` to 123, 123 ,123
```css
:root {
   --accent:123, 123, 123;
}
```

### **Default Variables**

These are some simple variables that offer basic customization to the user, such as core colors.
| Variable| Description | Valid Values | Default Value |
| --- | --- | --- | --- |
| `--accent` | Primary theme color used across the app. | RGB Color Codes | `3, 102, 214` |
| `--link-colour` | Used to color text links (Anchors). | RGB Color Codes | `48, 144, 255` |
| `--server-icon-size` | Height and Width of Guild (Server) Icons. | CSS Sizing Units | `35px` |
| `--server-icon-spacing` | Vertical spacing between Guild  Icons. | CSS Sizing Units | `8px` |
| `--server-container-padding` | Horizontal spacing of Guild Icons. | CSS Sizing Units | `10px` |
### Release Notes

* [Version 1.10](Release-notes), 14. Mar 2014
* [Version 1.09](Release-notes), 17. Feb 2014
* [Version 1.082](Release-notes), 11. Feb 2014

### Working with Javascript

[How to edit pages with JavaScript that modifies DOM](Working-with-JavaScript)

### Pinegrow Plugins

Plugin types:
* **Framework plugins** implement support for frameworks like Bootstrap, 960 Grid etc. They integrate in Pinegrow through Lib and Prop tabs. They define components, their properties and implement selectors or functions that auto-detect these components in DOM tree. Supported from version 1.082.
* **Actions, tools and filters**. Coming soon.

#### Loading a plugin

Open a page, go to **Page menu** on top of the page and select **Manage frameworks**. There you can activate / deactivate plugins for this page as well as load custom plugins. Once custom plugin is added it will be automatically loaded when the app starts.

#### Developing plugins

Check out [960 Grid plugin](https://github.com/matjaztrontelj/Pinegrow960Grid). It serves as a good starting point for developing simple framework plugins. More documentation will be available soon.

#### Debugging plugins

Open Chrome **Developers tools** in File menu.
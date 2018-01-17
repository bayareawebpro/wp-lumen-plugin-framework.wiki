ES6 Code Style - Single File Auth Vue Components can be found in `resources/assets/src`
Laravel Mix is included to compile your assets.  Feel free to customize these to your needs and recompile using `npm run production` or `npm run watch`

Add this snippet to any page to test the enqueued vue components via shortcodes.

`<div id="lumen_example">[auth_login] [auth_register]</div>`

![](https://cdn.rawgit.com/bayareawebpro/wp-lumen-plugin-framework/607cd8b9/resources/assets/screenshots/auth-components.png)
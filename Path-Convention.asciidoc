=== Path conventions
The following table contains general path conventions (in the +app+ directory) used in the application (+<module>+ is a placeholder for the given module's name):

[frame="topbot",options="header,footer"]
|======================
|Item  |Path convention
|Main application angular module       | app.module.js
|Business module angular module        | <module>/<module>.module.js
|Main Html file                        | index.html
|Dialog1 html file                     | <module>/dialog-1/dialog-1.html
|Cached dialog2 html file              | <module>/dialog-2/dialog-2.tpl.html
|Dialog2 controller                    | <module>/dialog-2/dialog-2.controller.js
|Dialog2 controller spec               | <module>/dialog-2/dialog-2.controller.spec.js
|Less module                           | <module>/<module>.less
|Image                                 | <module>/img/image.png
|Sprite Image                          | <module>/img/sprite/image.png
|======================
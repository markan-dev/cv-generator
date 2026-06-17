# CV Generator

## Overview

![showcase](examples/showcase.gif)

> [!NOTE]
> This project is hosted on <https://markan.codeberg.page/cv-generator>.

**CV Generator** is a Curriculum Vitae generator written in `JavaScript`. It
utilizes the [html2pdf](https://github.com/eKoopmans/html2pdf.js) library to
create `PDF` outputs.

You can view the [example CV](examples/cv.pdf).

It uses a custom [wrapper](script/ui_node.js) to manage `DOM` elements e.g.

```JavaScript
new UiNode({
    tag: "button",
    attributes: {
        class: "animated next",
        "data-title": "TITLE",
    },
    child_nodes: [
        new UiNode({
            tag: "span",
            text_content: "VALUE",
        }),
    ],
    listeners: {
        click: clickHandler
    },
})
```

will produce:

```html
<button class="animated-text" "data-title"="TITLE" onclick="clickHandler()">
    <span>VALUE</span>
<button>
```

## Prerequisites

- [browser-sync](https://browsersync.io/)

## Running

1. Navigate to the project directory:

```bash
cd CVGenerator
```

2. Start a server:

```bash
browser-sync start --server
```

## License

This project is licensed under the `MIT` License. See the [LICENSE](LICENSE)
file for details.

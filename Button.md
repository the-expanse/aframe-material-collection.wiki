A generic button with mouse events and animated ripple effect.

```HTML
<a-ui-button text-value="Button" class="intersectable"></a-ui-button>
```
| Attribute                        | Component Mapping                      | Default Value   |
| --------                         | -----------------                      | --------------- |
| width                            | geometry.width                         | 0.5             |
| height                           | geometry.height                        | 0.175           |
| color                            | material.color                         | #009688         |
| transparent                      | material.transparent                   | false           |
| font-color                       | text.color                             | #ffffff         |
| text-value                       | text.value                             | <empty>         |
| wrap-count                       | text.wrapCount                         | 10              |
| ripple-color                     | ui-ripple.color                        | #ffffff         |
| ripple-size                      | ui-ripple.size                         | {x:0.5,y:0.175} |
| ripple-z-index                   | ui-ripple.zIndex                       | 0.001           |
| disabled                         | ui-btn.disabled                        | false           |
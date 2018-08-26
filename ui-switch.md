A switch component to use instead of a checkbox

```HTML
<a-entity ui-switch></a-entity>
```
| Property                          | Description                                              | Type        | Default Value |
| --------                          | -----------------                                        | ----------- | ------------- |
| value                             | If the switch listens for mouse events                   | boolean     | false         |
| progressColor                     | The color of the rail when selected                      | string      | #4db6ac       |
| handleColor                       | The color of the handle                                  | string      | #009688       |
| handleDisabledColor               | The color of the handle when disabled                    | string      | #afafaf       |
| railColor                         | The color of the rail when not selected                  | string      | #ffffff       |
| switchDuration                    | The duration of the switch animation                     | int         | 350           |
| handleZIndex                      | The z-index or z offset of the handle to raise it up     | number      | 0.01          |
| intersectableClass                | The class to apply to the handle to allow cursor input   | string      | intersectable |
| disabled                          | The switch responds to mouse events or not               | boolean     | false         |


### Events

| Name | Description |
| --- | --- |
| ui-switch-changed | Triggered when the switch is toggled. |
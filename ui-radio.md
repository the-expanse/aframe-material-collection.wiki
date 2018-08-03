A single selection radio component
```HTML
<a-entity>
    <a-entity ui-radio></a-entity>
    <a-entity ui-radio="selected:true;"></a-entity>
    <a-entity ui-radio="disabled:true;"></a-entity>
</a-entity>
```
| Property                         | Description                                              | Type        | Default Value |
| --------                         | -----------------                                        | ----------- | ------------- |
| value                            | The radio state.                                         | boolean     | false         |
| selectedRadius                   | The radius of the inner selected circle                  | number      | 0.045         |
| selectedColor                    | The color of the radio when selected                     | string      | #009688       |
| unselectedColor                  | The color of the radio when not selected                 | string      | #5f5f5f       |
| disabledColor                    | The color of the radio when disabled                     | string      | #afafaf       |
| disabled                         | The radio responds to mouse events or not                | boolean     | false         |


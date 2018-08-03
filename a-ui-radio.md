Create a radio group to only allow a single selection.
```HTML
<a-entity width="1.8">
    <a-ui-radio selected="true" class="intersectable"></a-ui-radio>
    <a-ui-radio class="intersectable"></a-ui-radio>
    <a-ui-radio disabled="true" class="intersectable"></a-ui-radio>
</a-entity>
```
| Attribute                        | Component Mapping                      | Default Value     |
| --------                         | -----------------                      | ----------------- |
| value                            | ui-checkbox.value                      | false             |
| color                            | ui-radio.selectedColor                 | #009688           |
| selected                         | ui-radio.selected                      | false             |
| disabled                         | ui-radio.disabled                      | false             |

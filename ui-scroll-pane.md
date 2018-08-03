A scroll-able content section with automatic clipping off off-screen entities. 
```HTML
<a-entity ui-scroll-pane="scrollPadding:0.1;width:2.4;height: 1.6">
      <a-entity class="container">
        <!-- Your content here -->
      </a-entity>
</a-entity>
```
| Property                         | Description                                              | Type        | Default Value |
| --------                         | -----------------                                        | ----------- | ------------- |
| width                            | The fixed width of the scroll panel                      | number      | 1.2           |
| height                           | The fixed height of the scroll panel                     | number      | 2.5           |
| scrollPadding                    | The space between the scroll bar and the content         | number      | 0.1           |
| scrollZOffset                    | The z-index or z offset of the scroll bar to raise it up | number      | 0             |
| scrollHandleColor                | The color of the handle on the scroll bar                | string      | #009688       |
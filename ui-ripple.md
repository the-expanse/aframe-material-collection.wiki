A ripple animation for buttons

```HTML
<a-entity ui-ripple="size:0.3 0.3;zIndex:-0.001;color:#f48fb1"></a-entity>
```
| Property                         | Description                                              | Type        | Default Value              |
| --------                         | -----------------                                        | ----------- | -------------              |
| color                            | The color of the ripple                                  | string      | #ffffff                    |
| duration                         | The ripple animation duration                            | int         | 1000                       |
| fadeDuration                     | The fade animation duration                              | int         | 750                        |
| fadeDelay                        | The fade animation delay                                 | int         | 250                        |
| clampToSquare                    | Whether to contain ripple inside a clipped region        | boolean     | false                      |
| size                             | The size of the ripple                                   | vec2        | {x:1,y:1}                  |
| zIndex                           | The z offset of the ripple                               | number      | -0.001                     |
| segments                         | The number of segments in the circle ripple geometry     | int         | 6                          |


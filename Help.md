This is Shdr's Help page.

# Update modes
## Auto Update
This update mode will recompile your shaders and update the viewer upon every keystroke in the editor.
Choose auto update if you would like to see your changes immediately. If you are experiencing delays or lags in this mode, please use a less demanding update mode.
## ENTER Update
This mode will update the viewer everytime the <ENTER> key is used in the editor.
## Ctrl+S Update
This mode will update the viewer everytime the key combination <CTRL> and <S> is used in the editor.

# Available Uniforms
```
uniform mat3 normalMatrix;
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;
uniform vec2 resolution;
uniform float time;
```

# Available Attributes
```
attribute vec3 position;
attribute vec3 normal;
```
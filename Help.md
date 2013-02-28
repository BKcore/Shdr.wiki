This is Shdr's Help page.

## Summary
* [Update Modes](#upmodes)
   * [Auto Update](#upauto)
   * [ENTER Update](#upenter)
   * [Ctrl+S Update](#upctrls)
* [Available Uniforms](#unif)
* [Available Attributes](#attr)

## <a id="upmodes"></a>Update modes
### <a id="upauto"></a>Auto Update
This update mode will recompile your shaders and update the viewer upon every keystroke in the editor.
Choose auto update if you would like to see your changes immediately. If you are experiencing delays or lags in this mode, please use a less demanding update mode.
### <a id="upenter"></a>ENTER Update
This mode will update the viewer everytime the <ENTER> key is used in the editor.
### <a id="upctrls"></a>Ctrl+S Update
This mode will update the viewer everytime the key combination <CTRL> and <S> is used in the editor.

## <a id="unif"></a>Available Uniforms
```
uniform mat3 normalMatrix;
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;
uniform vec2 resolution;
uniform float time;
```

## <a id="attr"></a>Available Attributes
```
attribute vec3 position;
attribute vec3 normal;
```
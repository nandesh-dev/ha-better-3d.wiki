# Structure
```yaml
type: custom:ha-better-3d
active_scene: "\"primary_scene\""              # Expression<String>
scenes:
  primary_scene:                               # Scene Config
    ...
  secondary_scene:                             # Scene Config
    ...
```
> [!NOTE]
> Notice the weird quotes and the Expression type? You can find more info below the in [Expression Section](https://github.com/nandesh-dev/ha-better-3d/wiki/Configuration#expression).

## Scene
```yaml
active_camera: "\"primary_camera\""            # Expression<String>
background_color:  new Color("#eeeeee")        # Expression<Color>
cameras:
  primary_camera: ...                          # Camera Config
  secondary_camera: ...
objects:
  light:                                       # Object Config
    ...
  table:                                       # Object Config
    ...
  floor:                                       # Object Config
    ...
```

### Cameras

#### Orbital Perspective Camera

```yaml
type: orbital.perspective                       # String
fov: "50"                                       # Expression<Number>
near: "0.1"                                     # Expression<Number>
far: "10000"                                    # Expression<Number>
position:
  x: "500"                                      # Expression<Number>
  y: "50"                                       # Expression<Number>
  z: "-100"                                     # Expression<Number>
look_at:
  x: "0"                                        # Expression<Number>
  y: "0"                                        # Expression<Number>
  z: "0"                                        # Expression<Number>
```
### Objects

#### 2D Card
```yaml
type: card.2d                                   # String
config:                                         # Card Config
  type: picture
  image: https://raw.githubusercontent.com/nandesh-dev/ha-better-3d/main/assets/favicon.png
size:
  height: "\"auto\""                            # Expression<CSS Height>
  width: "\"auto\""                             # Expression<CSS Width>
position:
  x: "0"                                        # Expression<Number>
  y: "0"                                        # Expression<Number>
  z: "0"                                        # Expression<Number>
rotation:
  x: "0"                                        # Expression<Number>
  y: "Math.PI / 2"                              # Expression<Number>
  z: "0"                                        # Expression<Number>
scale:
  x: "1"                                        # Expression<Number>
  y: "1"                                        # Expression<Number>
  z: "1"                                        # Expression<Number>
visible: "true"                                 # Expression<Boolean>
```

#### 3D Card
```yaml
type: card.3d                                   # String
config:                                         # Card Config
  type: picture
  image: https://raw.githubusercontent.com/nandesh-dev/ha-better-3d/main/assets/favicon.png
size:
  height: "\"auto\""                            # Expression<CSS Height>
  width: "\"auto\""                             # Expression<CSS Width>
position:
  x: "0"                                        # Expression<Number>
  y: "0"                                        # Expression<Number>
  z: "0"                                        # Expression<Number>
rotation:
  x: "0"                                        # Expression<Number>
  y: "Math.PI / 2"                              # Expression<Number>
  z: "0"                                        # Expression<Number>
scale:
  x: "1"                                        # Expression<Number>
  y: "1"                                        # Expression<Number>
  z: "1"                                        # Expression<Number>
visible: "true"                                 # Expression<Boolean>
```

#### GLB Model
```yaml
type: model.glb                                 # String
url: "\"/local/models/table.glb\""              # Expression<String>
position:
  x: "0"                                        # Expression<Number>
  y: "0"                                        # Expression<Number>
  z: "0"                                        # Expression<Number>
rotation:
  x: "0"                                        # Expression<Number>
  y: "Math.PI / 2"                              # Expression<Number>
  z: "0"                                        # Expression<Number>
scale:
  x: "1"                                        # Expression<Number>
  y: "1"                                        # Expression<Number>
  z: "1"                                        # Expression<Number>
visible: "true"                                 # Expression<Boolean>
```

#### Point Light
```yaml
type: light.point                               # String
position:
  x: "15"                                       # Expression<Number>
  y: "4"                                        # Expression<Number>
  z: "10"                                       # Expression<Number>
intensity: "2000"                               # Expression<Number>
color: new Color("#ffffff")                     # Expression<Color>
visible: "true"                                 # Expression<Boolean>
```

#### Ambient Light
```yaml
type: light.ambient                             # String
intensity: "1"                                  # Expression<Number>
color: new Color("#ffffff")                     # Expression<Color>
visible: "true"                                 # Expression<Boolean>
```

# Expression
Expressions are simply [JavaScript evaluation expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators) which have access to Home Assistant entity states, object properties, camera properties and more so you can configure things just as you want.  

**Why are there weird quotes around some values?**  

Expressions of type string (written as Expression<String> in the docs) need to be treated as actual string values. If you write `"name"` in YAML, the quotes might get removed, and it will become just `name`, which is not valid. Strings must have quotes around them.  
To make sure it's still treated as a string, you can add extra quotes. For example, both `'"name"'` and `"\"name\""` will be correctly understood as `"name"`.

For colors, something like `new Color("#FFFFFF")` works fine as is. You can also write it as a string like `"new Color(\"#FFFFFF\")"`. In both cases, YAML only removes the outer quotes, so the expression will still work as expected.

## Entities
This object provides access to live entity states. These states can be found in the [developer tools states](https://my.home-assistant.io/redirect/developer_states/) page.
| Expression | Value |
|---|---|
|Entities["fan.fan"]|"on"|
|Entities["fan.fan.percentage"]|20|
> [!TIP]
> Notice that here "percentage" is an attribute but it can still be used in Better 3D as a nested state.
```ts
type Entities = { [name: string]: any }
```

## Camera
This object provides the currently active camera's position and rotation.
| Expression | Value |
|---|---|
|Camera.position.x|10|
```ts
type Camera = {
   position: {
     x: number
     y: number
     z: number
   }
   rotation: {
     x: number
     y: number
     z: number
   }
}
```

## Self
This provides object's own properties, these can change depending on the type of object. Most common once are position, rotation, color, etc.
> [!WARNING]
> This feature is still in development and requires more documentation.

## Math
This object is just the standard [JavaScript Math module](https://www.w3schools.com/js/js_math.asp).

## Color
This is the [Color](https://threejs.org/docs/#api/en/math/Color) class provided by [ThreeJS](https://threejs.org/). An example is given below.  
```yaml
point_light:
  type: light.point
    position:
      x: "-15"
      "y": "20"
      z: "10"
    intensity: Entities['light.lamp.brightness']*20
    color: new Color(...Entities["light.lamp.rgb_color"].map(a=>a/255))
    visible: Entities['light.lamp'] == "on"
```
The example assumes the `light.lamp` entity has the `rgb_color` and `brightness` properties, these can be found in the Home Assistant [developer tools states](https://my.home-assistant.io/redirect/developer_states/) page. The `...` operator spreads the rgb values, `.map(a=>a/255)` divides all the values by 255 (`Color` class requires value between 0 to 1 while Home Assistant gives value in range 0 to 255). 
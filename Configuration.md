```yaml
type: custom:ha-better-3d
active_scene: "\"primary_scene\""              # Expression<String>
scenes:
  primary_scene:                               # Scene Config
    ...
  secondary_scene:                             # Scene Config
    ...
```

# Scene
```yaml
active_camera: "\"primary_camera\""            # Expression<String>
background_color:  Color.fromHEX("#eeeeee")    # Expression<Color>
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

## Cameras

### Orbital Perspective Camera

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
## Objects

### Card
```yaml
type: card                                      # String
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

### GLB Model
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

### Point Light
```yaml
type: light.point                               # String
position:
  x: "15"                                       # Expression<Number>
  y: "4"                                        # Expression<Number>
  z: "10"                                       # Expression<Number>
intensity: "2000"                               # Expression<Number>
color: Color.fromHEX("#ffffff")                 # Expression<Color>
visible: "true"                                 # Expression<Boolean>
```

### Ambient Light
```yaml
type: light.ambient                             # String
intensity: "1"                                  # Expression<Number>
color: Color.fromHEX("#ffffff")                 # Expression<Color>
visible: "true"                                 # Expression<Boolean>
```
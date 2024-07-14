# Planet data is a json file
## Valid attributes:

### Basic info, e.g. position:
`xpos`: integer, X position of the planet

`ypos`: integer, Y position of the planet

`zpos`: integer, Z position of the planet

`yaw`: integer, yaw of the planet

`pitch`: integer, pitch of the planet

`roll`: integer, roll of the planet

`scale`: integer, size of the planet

### Visual info, e.g. texture:

`texture_id`: string, the 

`glowing`: boolean, whether the planet is glowing

#### If glowing is true the following info is required:
`"core_color": {
        "r": 
        "g": 
        "b": 
}`
      "bloom_color": {
        "r": 
        "g": 
        "b": 
      }
// the core color represent the inner color of the glowing object. so most suns/stars its set to 255 each. the maximum is 255
// the bloom color represents the outer bloom color( to make a black hole all core values need to be 0 and bloom to be 255)

layer(represents how detailed you want the glowing object to be[sweet spot 64]

ringed(logic to clarify if the object has rings)

//if ringged if true then it needs ring data (the current largest ring system is of j1407b)
//the data in rings goes like this
"ring_data": {
        "ring1": {
          "texture_id": "jb1",
          "radius": 3000,
          "scale_radius": 6300.0,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        },
        "ring2": {
          "texture_id": "jb2",
          "radius": 6000,
          "scale_radius": 14028.0,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        },
        "ring3": {
          "texture_id": "jb3",
          "radius": 9000,
          "scale_radius": 28000,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        },
        "ring4": {
          "texture_id": "jb4",
          "radius": 12000,
          "scale_radius": 56000,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        },
        "ring5": {
          "texture_id": "jb5",
          "radius": 15000,
          "scale_radius": 112000,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        },
        "ring6": {
          "texture_id": "jb6",
          "radius": 18000,
          "scale_radius": 224000,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        }
      }

//radius indicates radius from centre of main object. this is required for distance calculation but can be played with
// scale radius indicates the size of rings individually not mainobject+(scaleradius)

//since rings can be tilted. logic for it has been added.

use the best suited logic.

flip_y: it is used for flat rings as in for saturn in thhe mod. 
flip_x
flip_z

// flip the axis which you think the ring faces the most. so multiple flips can be done as well
// for genral data uranus rings are flipped to x

attached_dimention_id(clarifies which dimention target for rendering

skybox_data:
//contains skybox data
`
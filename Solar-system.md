Solar system files are stored under the cosmic namespace, in the cosmic_data folder. 

> data
> > your_namespace
> > > etc

> > cosmic
> > > cosmic_data
> > > > solar_system_1.json
> > > > solar_system_2.json
> > > > etc


## Attributes
"planet_data": {
    "sun": {
      "x": int, x position
      "y": int, y position
      "z": int, z position
      "yaw": int, yaw
      "pitch": int, pitch
      "roll": int, roll
      "scale": int, scale (thousands are recommended)
      "texture_id": "none",
      "collision": false,
      "glowing": true,
      "ringed": false,
      "layer": 64,
      "core_color": {
        "r": 255,
        "g": 255,
        "b": 255
      },
      "bloom_color": {
        "r": 64,
        "g": 16,
        "b": 8
      }
    },
    "mercury": {
      "x": 1,
      "y": 200,
      "z": 1,
      "yaw": 6,
      "pitch": -6,
      "roll": -6,
      "scale": 400,
      "texture_id": "mercury",
      "collision": true,
      "travel_to": "cosmos:mercury_wasteland",
      "glowing": false,
      "ringed": false
    },
    "venus": {
      "x": -9000,
      "y": 400,
      "z": -4000,
      "yaw": 5,
      "pitch": 5,
      "roll": -5,
      "scale": 830,
      "texture_id": "venus",
      "collision": true,
      "travel_to": "cosmos:venuslands",
      "glowing": false,
      "ringed": false
    },
    "earth": {
      "x": -24000,
      "y": 450,
      "z": 5000,
      "yaw": -7,
      "pitch": 7,
      "roll": 7,
      "scale": 900,
      "texture_id": "earth",
      "collision": true,
      "travel_to": "minecraft:overworld",
      "glowing": false,
      "ringed": false
    },
    "moon": {
      "x": -21500,
      "y": 250,
      "z": 3500,
      "yaw": 4,
      "pitch": 5,
      "roll": 0,
      "scale": 300,
      "texture_id": "moon",
      "collision": true,
      "travel_to": "cosmos:earth_moon",
      "glowing": false,
      "ringed": false
    },
    "mars": {
      "x": -41000,
      "y": 500,
      "z": 18000,
      "yaw": 7,
      "pitch": -6,
      "roll": -5,
      "scale": 530,
      "texture_id": "mars",
      "collision": true,
      "travel_to": "cosmos:marslands",
      "glowing": false,
      "ringed": false
    },
    "jupiter": {
      "x": 17500,
      "y": 750,
      "z": -53000,
      "yaw": 90,
      "pitch": 1,
      "roll": -1,
      "scale": 1900,
      "texture_id": "jupiter",
      "collision": true,
      "travel_to": "cosmos:jupiterlands",
      "glowing": false,
      "ringed": true,
      "ring_data": {
        "ring1": {
          "texture_id": "jup",
          "radius": 3000,
          "scale_radius": 1000,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        }
      }
    },
    "europa": {
      "x": 10000,
      "y": 350,
      "z": -49000,
      "yaw": 10,
      "pitch": 10,
      "roll": -3,
      "scale": 260,
      "texture_id": "europa",
      "collision": true,
      "travel_to": "cosmos:europa_lands",
      "glowing": false,
      "ringed": false
    },
    "saturn": {
      "x": -65000,
      "y": 650,
      "z": 30000,
      "yaw": 3,
      "pitch": 2,
      "roll": 2,
      "scale": 1450,
      "texture_id": "saturn",
      "collision": true,
      "travel_to": "cosmos:saturn_lands",
      "glowing": false,
      "ringed": true,
      "ring_data": {
        "ring1": {
          "texture_id": "sat",
          "radius": 1500,
          "scale_radius": 3500,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        }
      }
    },
    "uranus": {
      "x": 100,
      "y": 700,
      "z": 80000,
      "yaw": 85,
      "pitch": -80,
      "roll": 4,
      "scale": 1250,
      "texture_id": "uranus",
      "collision": true,
      "travel_to": "cosmos:uranus_lands",
      "glowing": false,
      "ringed": true,
      "ring_data": {
        "ring1": {
          "texture_id": "ur",
          "radius": 1350,
          "scale_radius": 2100,
          "flip_y": false,
          "flip_x": true,
          "flip_z": false
        }
      }
    },
    "neptune": {
      "x": 90000,
      "y": 470,
      "z": 90000,
      "yaw": 186,
      "pitch": 6,
      "roll": -6,
      "scale": 1100,
      "texture_id": "neptune",
      "collision": true,
      "travel_to": "cosmos:neptune_lands",
      "glowing": false,
      "ringed": true,
      "ring_data": {
        "ring1": {
          "texture_id": "nep",
          "radius": 1200,
          "scale_radius": 1700,
          "flip_y": true,
          "flip_x": false,
          "flip_z": false
        }
      }
    },
    "pluto": {
      "x": 45000,
      "y": 300,
      "z": 121000,
      "yaw": 3,
      "pitch": 10,
      "roll": -10,
      "scale": 210,
      "texture_id": "pluto",
      "collision": true,
      "travel_to": "cosmos:plutowastelands",
      "glowing": false,
      "ringed": false
    }
  },
  "attached_dimention_id": "cosmos:solar_sys_d",
  "skybox_data": {
    "attached_skybox_texture_id": "skybox_solar",
    "yaw": 23,
    "pitch": 23,
    "roll": 23
  },
  "dimensional_data": {
    "dimension_type": "space",
    "weather": false,
    "clouds": false,
    "gravity": 0,
    "air_resistance": 1
  },
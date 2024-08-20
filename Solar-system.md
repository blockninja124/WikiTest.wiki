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
"planet_data": JSON object, see the page on planet data
"attached_dimention_id": string, must be a namespace:name linking to a dimension
"skybox_data": JSON object, contains the following:

<details>
<summary=“Skybox data”>

</details>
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
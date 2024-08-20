Solar system files are stored under the cosmic namespace, in the cosmic_data folder. 

> data
> > your_namespace
> > > etc

> > cosmos
> > > cosmic_data
> > > > solar_system_1.json
> > > > solar_system_2.json
> > > > etc


## Attributes
`"planet_data"`: JSON object, see the page on planet data

`"attached_dimention_id"`: string, must be a namespace:name linking to a valid dimension

`"skybox_data"`: JSON object, contains the following:

<details>
<summary>Skybox data</summary>

`"attached_skybox_texture_id"`: string, name of a texture in `…/assets/cosmic/textures` (file extension not needed)

`"yaw"`: int, yaw of skybox

`"pitch"`: int, pitch of skybox

`"roll"`: int, roll of skybox

***

</details>

`“dimensional_data"`: JSON object, see the page on dimensional data

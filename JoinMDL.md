## About

JoinMDL combines multiple static models into one inside a map editor (yet to support more complicated models).

If you have ever run into the issue of having too many entities in the map, mainly due to your creatively abundant use of models, this is your solution

Before

![before](https://github.com/khanghugo/gchimp/blob/master/docs/join_model/before.png)

After

![after](https://github.com/khanghugo/gchimp/blob/master/docs/join_model/after.png)

## Setup

### Compile process
JoinMDL is only meant to be invoked as a CLI tool during map compilation process.

Add this tool call step to your map editor.
The step goes **BEFORE** CSG step and **AFTER** export, or ideally copy, step.

```sh
/path/to/gchimp join_mdl /path/to/map.map
```

So, your tool call is 

```sh
/path/to/gchimp
```

and your parameter is

```sh
join_mdl /path/to/map.map
```

### FGD Definitions

Include `gchimp.fgd` file from gchimp install to your editor for gchimp entities.

### gchimp_info

Create `gchimp_info` entity inside your map and populate the fields with your game install and gamedir name

## Usage

At this stage, you should have a lot of models on your map that you want to combine.

For any "cluster" of models, create a `gchimp_jmdl` entity nearby. This gchimp entity can be anywhere on the map, frankly, but you must keep in mind that the entity bounding box will extend to include all models and the position of the gchimp entity itself. 

This `gchimp_jmdl` entity will turn to your selected model displaying entity of choice during map compile. It will inherit every given attributes. You also must name `gchimp_jmdl` entity with `targetname`. You also must give the model output for the combined model resulted by the entity. It will be saved to the `gamedir` selected in `gchimp_info`.

With gchimp entity all set up, now, you should select model entities you want to merge, add `target` key to the entity, and points to the `gchimp_jmdl` entity.

Compile the map and check intermediate map file to verify.

There is also `trigger_gchimp_jmdl` that you can group all model displaying entities inside that brush to be a model. With that, you don't have to edit individual models.

### Tips

* You can rotate and scale the original model inside map editor and it just works. Add `scale` attribute to original model entity to scale them inside editor and it just works.
* ~~JoinMDL only works on basic static models. If your model has more than 1 bone, it is very likely that JoinMDL does not work. Your mileage may vary~~. It just works.
* Original model entities are automatically deleted by JoinMDL, you don't have to do anything not mentioned in the **Usage** section.
* Since the output of `gchimp_jmdl` is a model entity, you can link the output entity to other entities in the map.




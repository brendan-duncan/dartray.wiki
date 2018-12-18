DartRay supports loading scenes in the [PBRT scene file format](https://github.com/mmp/pbrt-v2/blob/master/docs/fileformat.pdf). 

A PBRT file is a plain text file that consists of a series of statements. The overall layout of a scene file is as follows:

     [Dependency Renders]
     [Render Settings]
     [Camera]
     WorldBegin
       [Lights]
       [Geometry]
     WorldEnd # Render starts here

### Comments
A comment begins with **#** and extend the rest of the line. Comments are ignored by the loader and can be used to disable sections of a scene or add annotations.

### Statements
A statement contains a command name and a parameter list, though some commands don't require a parameter list.

      Translate 0 10 0
      # The Translate command with three positional parameters. This will apply a translation to the 
      # current transformation by 10 units in y direction.

      Material "matte" "color Kd" [.4 .4 .4]
      # The Material command with one positional parameter (specifying the type of material), and one named 
      # parameter, which is passed to the created matte material object to set the Kd color value to 
      # [.4 .4 .4].

### Parameter Lists
There are two types of parameters: positional and named. Positional parameters are always required by the command, but named parameters always have default values and are only necessary to be specified if you are changing the value from its default. Some commands do not require any parameters; some require only positional; some only named; and some use both.

A named parameter uses the form: _"type name"_ value. For example:<br>
**"color Kd" [.4 .4 .4]** specifies a color parameter named Kd with a value of 3 floats.<br>
**"float radius" [10]** specifies a float parameter named radius with a single float value.<br>
Because DartRay consists mostly of extensions built on a light weight core foundation, the scene loader don't know anything about types of parameters needed an extension, which is why specifying the type of a parameter is necessary.

The supported types of parameters are: _integer, float, point, vector, normal, bool, string, texture, color, rgb, spectrum, xyz, and blackbody_.

### WorldBegin / WorldEnd
The scene, including all lights, materials and geometry, are defined between the **WorldBegin** and **WorldEnd** commands. The render will be invoked on the WorldEnd command.

### Include statements
You can use the statement<br>
**Include _"filename"_**<br>
to load another file into the current file in-place. The contents of _"filename"_ will be parsed as if it were in the current file.

### Transformations
As a scene is parsed, the loader keeps track of the current transformation matrix. This transformation is applied to cameras, lights and geometry as they are created. Some commands, such as Translate or Rotate, affect the current transformation. The current transformation is also reset to identity on _WorldBegin_.

**Transformation Commands**

     Identity
     Translate x y z
     Scale x y z
     Rotate angle x y z
     LookAt ex ey ez lx ly lz ux uy uz
     CoordinateSystem "name"
     CoordSysTransform "name"
     Transform m00 ... m33
     ConcatTransform m00 ... m33

**Transformation Stack**<br>
The current transformation can be pushed / popped from the transformation stack, allowing objects to affect the transformation without affecting other objects. The following commands will push and pop the transformation onto the transformation stack:

     TransformBegin
     TranformEnd
     ObjectBegin
     ObjectEnd
     AttributeBegin
     AttributeEnd

**Animating Transforms**<br>

     TransformTimes start end
     ActiveTransform [StartTime | EndTime | All]

**Transformation Example**

     # A motion-blurred sphere
     AttributeBegin
       Translate 0 10 0
       ActiveTransform StartTime
       Rotate 90 1 0 0
       ActiveTransform EndTime
       Rotate 120 0 1 0
       ActiveTransform All
       Material "matte"
       Shape "sphere"
     AttributeEnd


### Graphics State
As the scene file is parsed, a current graphics state is maintained that is applied to geometry and lights that are created. This includes texture, area light, material, transformation, and orientation properties.

**Surface Orientation**<br>

     ReverseOrientation

**Attribute Stack**<br>
The current graphics state can be pushed and popped from the attribute stack. This allows you to modify the graphics state for certain objects without affecting others. The following commands push/pop the graphics state:

     AttributeBegin
     AttributeEnd
     ObjectBegin
     ObjectEnd


##Object Instancing

     ObjectBegin _"name"_
     ObjectEnd
     ObjectInstance _"name"_


## Render Settings
The following commands affect the settings used to render the scene.<br>

**Accelerator** _"type" &lt;parameters&gt;_<br>

**Pixels** _"type" &lt;parameters&gt;_<br>

**Sampler** _"type" &lt;parameters&gt;_<br>

**PixelFilter** _"type" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"type" &lt;parameters&gt;_<br>

**VolumeIntegrator** _"type" &lt;parameters&gt;_<br>

**Renderer** _"type" &lt;parameters&gt;_<br>


## Accelerators
Accelerators improve rendering performance by optimizing how rays do intersection tests with the geometry in the scene.<br>

**Accelerator** _"bvh" &lt;parameters&gt;_<br>

**Accelerator** _"grid" &lt;parameters&gt;_<br>

**Accelerator** _"kdtree" &lt;parameters&gt;_<br>

**Accelerator** _"bruteforce" &lt;parameters&gt;_<br>


## Pixel Samplers
Pixel Samplers control the order in which pixels are evaluated for rendering. This controls which pixel is to be rendered, not the samples within the pixel, which is controlled by the **Sampler**.<br>

**Pixels** _"tile" &lt;parameters&gt;_<br>

**Pixels** _"random" &lt;parameters&gt;_<br>

**Pixels** _"linear" &lt;parameters&gt;_<br>


## Samplers
A Sampler controls the number and position on the image plane to generate rays through. Most Samplers will use a Pixel Sampler to control which pixel to generate sub-samples for.<br>

**Sampler** _"adaptive" &lt;parameters&gt;_<br>

**Sampler** _"bestcandidate" &lt;parameters&gt;_<br>

**Sampler** _"halton" &lt;parameters&gt;_<br>

**Sampler** _"lowdiscrepency" &lt;parameters&gt;_<br>

**Sampler** _"random" &lt;parameters&gt;_<br>

**Sampler** _"stratified" &lt;parameters&gt;_<br>


## Pixel Filters
Pixel Filters control how samples are blended to generate the pixel color of the output image.<br>

**PixelFilter** _"box" &lt;parameters&gt;_<br>

**PixelFilter** _"gaussian" &lt;parameters&gt;_<br>

**PixelFilter** _"sinc" &lt;parameters&gt;_<br>

**PixelFilter** _"mitchell" &lt;parameters&gt;_<br>

**PixelFilter** _"triangle" &lt;parameters&gt;_<br>


## Surface Integrators
Surface Integrators control how light is reflected back from a surface in the direction that a ray is coming from. This takes into account the lights in the scene and the surface material properties.<br>

**SurfaceIntegrator** _"ambientocclusion" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"diffuseprt" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"directlighting" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"glossyprt" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"igi" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"irradiancecache" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"path" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"photonmap" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"whitted" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"useprobes" &lt;parameters&gt;_<br>

**SurfaceIntegrator** _"dipolesubsurface" &lt;parameters&gt;_<br>


## Cameras
**Camera** _"perspective" &lt;parameters&gt;_<br>

**Camera** _"orthographic" &lt;parameters&gt;_<br>

**Camera** _"environment" &lt;parameters&gt;_<br>


## Lights
**Light** _"distant" &lt;parameters&gt;_<br>

**Light** _"point" &lt;parameters&gt;_<br>

**Light** _"spot" &lt;parameters&gt;_<br>

**Light** _"infinite" &lt;parameters&gt;_<br>

**Light** _"goniometric" &lt;parameters&gt;_<br>

**Light** _"projection" &lt;parameters&gt;_<br>


## Area Lights
**AreaLightSource** _"diffuse" &lt;parameters&gt;_<br>


## Materials
**Material** _"glass" &lt;parameters&gt;_<br>

**Material** _"kdsubsurface" &lt;parameters&gt;_<br>

**Material** _"matte" &lt;parameters&gt;_<br>

**Material** _"measured" &lt;parameters&gt;_<br>

**Material** _"metal" &lt;parameters&gt;_<br>

**Material** _"mirror" &lt;parameters&gt;_<br>

**Material** _"plastic" &lt;parameters&gt;_<br>

**Material** _"shinymetal" &lt;parameters&gt;_<br>

**Material** _"substrate" &lt;parameters&gt;_<br>

**Material** _"subsurface" &lt;parameters&gt;_<br>

**Material** _"translucent" &lt;parameters&gt;_<br>

**Material** _"uber" &lt;parameters&gt;_<br>


## Textures
**Texture** _"bilerp" &lt;parameters&gt;_<br>

**Texture** _"checkerboard" &lt;parameters&gt;_<br>

**Texture** _"constant" &lt;parameters&gt;_<br>

**Texture** _"dots" &lt;parameters&gt;_<br>

**Texture** _"fbm" &lt;parameters&gt;_<br>

**Texture** _"imagemap" &lt;parameters&gt;_<br>

**Texture** _"marble" &lt;parameters&gt;_<br>

**Texture** _"mix" &lt;parameters&gt;_<br>

**Texture** _"scale" &lt;parameters&gt;_<br>

**Texture** _"uv" &lt;parameters&gt;_<br>

**Texture** _"windy" &lt;parameters&gt;_<br>

**Texture** _"wrinkled" &lt;parameters&gt;_<br>


## Shapes
**Shape** _"cone" &lt;parameters&gt;_<br>

**Shape** _"cylinder" &lt;parameters&gt;_<br>

**Shape** _"disk" &lt;parameters&gt;_<br>

**Shape** _"heightfield" &lt;parameters&gt;_<br>

**Shape** _"hyperboloid" &lt;parameters&gt;_<br>

**Shape** _"loopsubdiv" &lt;parameters&gt;_<br>

**Shape** _"nurbs" &lt;parameters&gt;_<br>

**Shape** _"paraboloid" &lt;parameters&gt;_<br>

**Shape** _"sphere" &lt;parameters&gt;_<br>

**Shape** _"trianglemesh" &lt;parameters&gt;_<br>


## Volume Regions
**Volume** _"exponential" &lt;parameters&gt;_<br>

**Volume** _"homogeneous" &lt;parameters&gt;_<br>

**Volume** _"volumegrid" &lt;parameters&gt;_<br>


## Volume Integrators

**VolumeIntegrator** _"emission" &lt;parameters&gt;_<br>

**VolumeIntegrator** _"single" &lt;parameters&gt;_<br>

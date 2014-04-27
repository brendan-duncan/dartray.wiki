DartRay supports loading scenes in the PBRT [scene file format](http://pbrt-katana.googlecode.com/git-history/2b55cff87b47cbaef863a53878b1c89183e4f716/pbrt-v2/docs/fileformat.pdf). 

A PBRT file is a plain text file.

###Comments
A comment begins with **#** and extend the rest of the line. Comments are ignored and can be used to disable sections of a scene or add annotations.

###Commands
A command contains a type name and a parameter list.

###Parameter Lists
A command can have two types of parameters: positional and named. 
Some commands don't take any parameters. Some only positional, some only named, and some both.

A named parameter uses the form: "type name" value.<br>
For example:<br>
**"color Kd" [.4 .4 .4]** specifies a color parameter named Kd with a value of 3 floats.<br>
**"float radius" [10]** specifies a float parameter named radius with a single float value.

The supported types of parameters are: _integer, float, point, vector, normal, bool, string, texture, color, rgb, spectrum, xyz, and blackbody_.

###Command Examples

      Translate 0 10 0
      # Translates the current transformation by 10 units in y

      Material "matte" "color Kd" [.4 .4 .4]
      # Sets the current material to the 'matte' type, and set the Kd color parameter to [.4 .4 .4]

###Basic Scene Format

     [Render Settings]
     [Camera]

     WorldBegin
       [lights]
       [geometry]
     WorldEnd # Render starts here

###Render Settings
These optional commands define the renderer, sampler, filter, and film to use.

###Camera
A camera and its transformation should be defined.

###WorldBegin / WorldEnd
The scene, including all lights, materials and geometry, are defined between the **WorldBegin** and **WorldEnd** commands. The render will be invoked on the WorldEnd command.

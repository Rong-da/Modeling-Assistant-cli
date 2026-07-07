\##Blender 3D Operation Skills

This skill enables automated control of Blender software through the command-line interface provided by the `cli-anything` project.

\###Quick Start

1\. \*\*Ensure the environment is ready\*\*: Blender has been installed and the corresponding CLI tool `blender-cli` has been generated via `cli-anything`.

2\. \*\*Import Skills\*\*:

&#x20;```python

&#x20;from skill.blender\_skill import BlenderSkill

&#x20;```

3\. \*\*Create Skill Instances and Execute Tasks\*\*:

&#x20;```python

&#x20;```# Initialize skills, specify the CLI tool path (you can directly write the command name if it's in the PATH)```

&#x20;blender = BlenderSkill ( blender\_cli\_path="/path/to/blender-cli")

\#Example：  Render an animation

&#x20;result = blender.render\_animation(

&#x20;       blend\_file="/path/to/scene.blend",

&#x20;       output\_path="/output/render\_######.png",

&#x20;       start\_frame=1,

&#x20;       end\_frame=250,

&#x20;       resolution=(1920, 1080)

&#x20;   )

if result\["success"]:

&#x20;       print("Rendering successful!")

&#x20;       print(f"The output file is located at: {result\['stdout'].get('output\_dir')}")

&#x20;   else:

&#x20;       print(f"Rendering failed: {result\['error']}")

```

\### Detailed explanation of skills and methods

| method name | Functional Description | Main parameters |

| :--- | :--- | :--- |

| `render\_animation` |Rendering animation sequences | `blend\_file`, `output\_path`, `start\_frame`, `end\_frame`, `resolution` |

| `create\_primitive\_model` | Create basic geometry and export | `primitive\_type`, `output\_file`, `location`, `scale` |

| `apply\_modifier` | Apply modifiers to objects | `blend\_file`, `object\_name`, `modifier\_type`, `modifier\_settings` |

\### Advanced Configuration

Skill support is configured through environment variables：

```bash

\# Set default Blender CLI path

export BLENDER\_CLI\_PATH=/usr/local/bin/blender-cli


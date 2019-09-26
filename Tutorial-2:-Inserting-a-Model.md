In the [previous tutorial][prev-tutorial], we learned how to make a simple Revolve manager in Python.
Now we will see how to insert a model into a world.
A model can be any object - a sphere, a block, a cylinder, but also any 3D mesh that we define in [STL][stl-wiki] or [Collada][dae-wiki] format.
Let's start easy and use a simple sphere.

## Quickstart with SDF

Gazebo uses *SDFormat*, an XML file format, for defining environments and models.
The [SDF specification][sdf-spec] defines all the XML elements for describing world and models.
You can accurately describe all aspects of a model using SDF, whether the model is a simple chassis with wheels or a humanoid robot.
For example, if we want to insert a simple sphere, this is the SDF that we need to inject into the simulation:
```xml
<sdf version="1.5">
   <model name="sphere">
      <pose>1 0 0 0 0 0</pose>
      <link name="link">
         <pose>0 0 .5 0 0 0</pose>
         <collision name="collision">
            <geometry>
               <sphere><radius>0.5</radius></sphere>
            </geometry>
         </collision>
         <visual name="visual">
            <geometry>
               <sphere><radius>0.5</radius></sphere>
            </geometry>
         </visual>
      </link>
   </model>
</sdf>
```
It seem very confusing! Dont worry, the following is the explanation. 
There are top-level [elements](../blob/master/pyrevolve/sdfbuilder/element.py) of [`<sdf>`](../blob/master/pyrevolve/sdfbuilder/sdf.py) that should be noted:
* `<world>`: The world element encapsulates an entire world description including: models, scene, physics, joints, and plugins;
* [`<model>`](../blob/master/pyrevolve/sdfbuilder/model.py): The model element defines a complete robot or any other physical object;
* `<actor>`: A special kind of model which can have a scripted motion. This includes both global waypoint type animations and skeleton animations;
* `<light>`: The light element describes a light source.

It is important to note that that every SDF can be considered an array of one or more of elements.
This mean that in one SDF we can define the `<world>` environment and one or more `<model>` objects.

In order to make a `<model>` object, child elements are used to define it:
* `<static>`: If set to true, the model is immovable. Otherwise the model is simulated in the dynamics engine;
* [`<model>`](../blob/master/pyrevolve/sdfbuilder/model.py): A nested model element;
* [`<pose>`](../blob/master/pyrevolve/sdfbuilder/posable.py): A `position(x, y, z)` and `orientation(roll, pitch yaw)` with respect to the specified frame;
* [`<link>`](../blob/master/pyrevolve/sdfbuilder/link.py): A physical link with inertia, collision, and visual properties. A link must be a child of a model, and any number of links may exist in a model;
* [`<joint>`](../blob/master/pyrevolve/sdfbuilder/joint): A joint connections two links with kinematic and dynamic properties;
* `<plugin>`: A plugin is a dynamically loaded chunk of code. It can exist as a child of world, model, and sensor.

There are others, but these are the most prominent ones Revolve uses.

Finally, we should mention briefly important part of `<link>` element:
* [`<pose>`](../blob/master/pyrevolve/sdfbuilder/posable.py): A `position(x, y, z)` and `orientation(roll, pitch yaw)` with respect to the specified frame;
* [`<inertial>`](../blob/master/pyrevolve/sdfbuilder/inertial.py): The inertial properties of the link;
* [`<collision>`](../blob/master/pyrevolve/sdfbuilder/collision.py): The collision properties of a link. Note that this can be different from the visual properties of a link, for example, simpler collision models are often used to reduce computation time;
* [`<visual>`](../blob/master/pyrevolve/sdfbuilder/visual.py): The visual properties of the link. This element specifies the shape of the object (`box`, `cylinder`, etc.) for visualization purposes;
* [`<sensor>`](../blob/master/pyrevolve/sdfbuilder/sensor/sensor.py): The sensor tag describes the type and properties of a sensor.

Take another look on our SDF example above.
Now it is starting to make sense!
OK, let's insert it now in the simulator and see how it looks.

## Step 1: Inserting a model

Presuming you are writing within Revolve project
1. Withing the project root create an empty file `tutorial2.py`.
2. Make sure it is executable:
    ```bash
    sudo chmod +x tutorial2.py
    ```
3. Open the file with a text editor, add the following piece of code to the script, and save it:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    from pyrevolve.util.supervisor.supervisor_multi import DynamicSimSupervisor
    from pyrevolve import parser
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pyrevolve.gazebo.manage import WorldManager as World
    
    
    async def run():
        # Start Simulator
        settings = parser.parse_args()
        if settings.simulator_cmd != 'debug':
            simulator_supervisor = DynamicSimSupervisor(
                world_file=settings.world,
                simulator_cmd=settings.simulator_cmd,
                simulator_args=["--verbose"],
                plugins_dir_path=os.path.join('.', 'build', 'lib'),
                models_dir_path=os.path.join('.', 'models'),
                simulator_name='gazebo'
            )
            await simulator_supervisor.launch_simulator(port=settings.port_start)
            await asyncio.sleep(0.1)

        world = await World.create()
        if world:
            print("Connected to the simulator world.")
    
        sdf_model = """
        <sdf version ='1.5'>
            <model name ='sphere'>
                <pose>1 0 0 0 0 0</pose>
                <link name ='link'>
                    <pose>0 0 .5 0 0 0</pose>
                    <collision name ='collision'>
                        <geometry>
                            <sphere>
                                <radius>0.5</radius>
                            </sphere>
                        </geometry>
                    </collision>
                    <visual name ='visual'>
                        <geometry>
                            <sphere>
                                <radius>0.5</radius>
                            </sphere>
                        </geometry>
                    </visual>
                </link>
            </model>
        </sdf>"""

        await world.insert_model(sdf_model)
        await world.pause(True)
    
        while True:
            await asyncio.sleep(10.0)
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```

4. Create Python virtual environment:
    ```bash
    virtualenv .venv
    source .venv/bin/activate
    (.venv) pip install -r requirements.txt
    ```
**NOTE**: When the virtual environment is activated, you will see `(.venv)` designation appearing on the active line within your terminal window.
Revolve works within this environment in order to keep your installed Python isolated from unexpected changes.
Otherwise, if you feel proficient enough, you can install Revolve as part of your system.
For now, we will show examples from the virtual environment.

5. Run the script:
    ```bash
    (.venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial2.py
    ```

The output should be:
![](images/gazebo-sphere.png?raw=true)

We can see that it accuratelly renders the sphere in the world.
However, it can be a tedious and erroneous task to write this SDF models manually.
That is why Revolve can define this elements for you.
In the next step we will see how to do that in Python.


***


## TUTORIAL BROKEN FROM HERE ON
## Step 2: Inserting a model programatically

To create SDF models, Revolve has `sdfbuilder` submodule.
It defines all of the mentioned elements and makes it easy to define and nest them.

1. Replace with the following piece of code to the script:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pyrevolve.gazebo.manage import WorldManager as World
    from pyrevolve.sdfbuilder import Model, Link, SDF
    from pyrevolve.sdfbuilder.math import Vector3
    
    
    async def run():
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
        
        model = Model(
                name='sdf_model',
                static=True,
        )
        model.set_position(position=Vector3(0, 0, 1))
        link = Link('sdf_link')
        link.make_sphere(
                mass=10e10,
                radius=0.5,
        )
        link.make_color(0.7, 0.2, 0.0, 1.0)
        
        model.add_element(link)
        sdf_model = SDF(elements=[model])
        
        await world.insert_model(sdf_model)
        await world.pause(True)
        
        while True:
            await asyncio.sleep(10.0)
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```
1. Make sure you are using the virtual environment `(.venv)`.

1. Run the script:
    ```bash
    (.venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial2.py
    ```

The output should be:
![](images/gazebo-sphere-python.png?raw=true)

We can see that it is not the same sphere as above.
We changed the position and the colour.
Take a look in the code on how it is done.

# Final script

The final script should look like:
```python
#!/usr/bin/env python3
import asyncio
import os
import sys

here = os.path.dirname(os.path.abspath(__file__))
rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

from pygazebo.pygazebo import DisconnectError

from pyrevolve.gazebo.manage import WorldManager as World
from pyrevolve.sdfbuilder import Model, Link, SDF
from pyrevolve.sdfbuilder.math import Vector3


async def run():
    world = await World.create()
    if world:
        print("Connected to the simulator world.")

    model = Model(
            name='sdf_model',
            static=True,
    )
    model.set_position(position=Vector3(0, 0, 1))
    link = Link('sdf_link')
    link.make_sphere(
            mass=10e10,
            radius=0.5,
    )
    link.make_color(0.7, 0.2, 0.0, 1.0)

    model.add_element(link)
    sdf_model = SDF(elements=[model])

    await world.insert_model(sdf_model)
    await world.pause(True)
    while True:
        await asyncio.sleep(10.0)


def main():
    def handler(loop, context):
        exc = context['exception']
        if isinstance(exc, DisconnectError) \
                or isinstance(exc, ConnectionResetError):
            print("Got disconnect / connection reset - shutting down.")
            sys.exit(0)
        raise context['exception']

    try:
        loop = asyncio.get_event_loop()
        loop.set_exception_handler(handler)
        loop.run_until_complete(run())
    except KeyboardInterrupt:
        print("Got Ctrl+C, shutting down.")


if __name__ == "__main__":
    main()

```

You can find this example with other tutorial scripts within Revolve [experiments/examples](../blob/master/experiments/examples/) directory.

This tutorial gives you some basic idea of how it all works. Now, let us insert some robots into the world!

---
*See next: [Tutorial 3: Inserting a Robot][next-tutorial]*

---

[prev-tutorial]: ./Tutorial-1%3A-Making-Your-First-Script
[next-tutorial]: ./Tutorial-3%3A-Inserting-a-Robot
[sdf-spec]:      http://sdformat.org/spec
[stl-wiki]:      https://en.wikipedia.org/wiki/STL_%28file_format%29
[dae-wiki]:      https://en.wikipedia.org/wiki/COLLADA



---

# Page: index.md

# Welcome to anaStruct's documentation!

# Indices and tables

- `genindex`
- `modindex`
- `search`

<div class="toctree" maxdepth="3" caption="Contents:">

installation

getting_started

elements

supports

loads

plotting

calculation

loadcases

post_processing

element_node_interaction

vertex

saving

examples

</div>


---

# Page: installation.md

# Installation

You will need Python and a few packages as pre-requisites of the
anaStruct on your system.

## Install the Python

### Linux

Python is normally delivered on any Linux distribution. So you basically
just need to call the python keyword which is stored on your operating
system's path. To call version 3 of python on Linux you can use
<span class="title-ref">python3</span> in the terminal. You can check
installation status and version of the python on your system.

    python3 --version

In case you are missing the python on your system, you can install it
from the repositories of your system. For instance, on Ubuntu, you can
easily install python 3.9 with the following commands:

    sudo apt-get update
    sudo apt-get install python3.9

### Windows

On windows (and for other OS's too) you can download the installation
source of the version you prefer from the [Python's
website](https://www.python.org). You can choose between the various
versions and cpu architectures.

### Mac

For Mac OS install Python 3 using homebrew

    brew install python

## Install the prerequisites

You will need the [NumPy](https://numpy.org/) and
[SciPy](https://scipy.org/). packages to be able to use the anaStruct
package. However, if you are using the pip to install the package, it
will take care of all dependencies and their versions.

## Install the anaStruct

You can install anaStruct with pip! If you like to use the computational
backend of the package without having the plotting features, simply run
the code below in the terminal. Pip will install a headless version of
anaStruct (with no plotting abilities).

    python -m pip install anastruct

Otherwise you can have a full installation using the following code in
your terminal.

    python -m pip install anastruct[plot]

In case you need a specific version of the package, that's possible too.
Simple declare the version condition over the code in terminal.

    python -m pip install anastruct==1.4.1

Alternatively, you can build the package from the source by cloning the
source from the git repository. Updates are made regularly released on
[PyPi](https://pypi.org/), and if you'd like the bleeding edge newest
features and fixes, or if you'd like to contribute to the development of
[anaStruct](https://pypi.org/project/anastruct/), then install from
github.

    pip install git+https://github.com/ritchie46/anaStruct.git


---

# Page: getting_started.md

# Getting started

anaStruct is a Python implementation of the 2D Finite Element method for
structures. It allows you to do structural analysis of frames and
frames. It helps you to compute the forces and displacements in the
structural elements.

Besides linear calculations, there is also support for non-linear nodes
and geometric non linearity.

## Structure object

You start a model by instantiating a SystemElements object. All the
models state, i.e. elements, materials and forces are kept by this
object.

<div class="autoclass">

anastruct.fem.system.SystemElements

<div class="automethod">

\_\_init\_\_

</div>

</div>

### Example

``` python
from anastruct import SystemElements
ss = SystemElements()
```

This *ss* object now has access to several methods which modify the
state of the model. We can for instance create a structure.

``` python
ss.add_element(location=[[0, 0], [3, 4]], EA=5e9, EI=8000)
ss.add_element(location=[[3, 4], [8, 4]], EA=5e9, EI=4000)
```

Now we have elements, we need to define the supporting conditions of our
structure.

``` python
ss.add_support_hinged(node_id=1)
ss.add_support_fixed(node_id=3)
```

Finally we can add a load on the structure and compute the results.

``` python
ss.q_load(element_id=2, q=-10)
ss.solve()
```

We can take a look at the results of the calculation by plotting
different units we are interested in.

``` python
ss.show_structure()
```

![image](img/getting_started/structure.png)

``` python
ss.show_reaction_force()
```

![image](img/getting_started/reaction.png)

``` python
ss.show_axial_force()
```

![image](img/getting_started/axial_force.png)

``` python
ss.show_shear_force()
```

![image](img/getting_started/shear.png)

``` python
ss.show_bending_moment()
```

![image](img/getting_started/moment.png)

``` python
ss.show_displacement()
```

![image](img/getting_started/deflection.png)


---

# Page: elements.md

# Elements

The `SystemElements` class has several methods that help you model a
structure. These methods are;

``` python
add_truss_element
add_element
add_multiple_elements
discretize
```

A structure is defined by elements, which have their own state.

The elements are stored in `SystemElement.element_map`. This is a
dictionary with keys representing the element ids, and values being the
element objects. The element objects are implicitly created by the
`SystemElements` object.

The state of an element can be interesting when post-processing results.
For now we'll focus on the modelling part. Below you see the different
methods for modelling a structure.

## Standard elements

Standard elements have bending and axial stiffness and therefore will
implement shear force, bending moment, axial force, extension, and
deflection. Standard elements can be added with the following methods.

### Add a single element

<div class="automethod">

anastruct.fem.system.SystemElements.add_element

</div>

#### Example

``` python
ss = SystemElements(EA=15000, EI=5000)
ss.add_element(location=[[0, 0], [0, 5]])
ss.add_element(location=[[0, 5], [5, 5]])
ss.add_element(location=[[5, 5], [5, 0]])
ss.show_structure()
```

![image](img/elements/add_element.png)

### Add multiple elements

<div class="automethod">

anastruct.fem.system.SystemElements.add_multiple_elements

</div>

#### Example add_multiple_elements

``` python
ss = SystemElements(EI=5e3, EA=1e5)
ss.add_multiple_elements([[0, 0], [0, 10]], 10)
ss.show_structure()
```

![image](img/elements/add_multiple_elements.png)

<div class="automethod">

anastruct.fem.system.SystemElements.add_element_grid

</div>

#### Example add_element_grid

``` python
from anastruct import SystemElements
import numpy as np

# <3
t = np.linspace(-1, 1)
x = np.sin(t) * np.cos(t) * np.log(np.abs(t))
y = np.abs(t)**0.3 * np.cos(t)**0.5 + 1
# Scaling to positive interval
x = (x - x.min()) / (x - x.min()).max()
y = (y - y.min()) / (y - y.min()).max()

ss = SystemElements()
ss.add_element_grid(x, y)
ss.show_structure()
```

![image](img/elements/heart.png)

## Truss elements

Truss elements don't have bending stiffness and will therefore not
implement shear force, bending moment and deflection. It does model
axial force and extension.

### add_truss_element

<div class="automethod">

anastruct.fem.system.SystemElements.add_truss_element

</div>

## Discretization

You can discretize an element in multiple smaller elements with the
discretize method.

<div class="automethod">

anastruct.fem.system.SystemElements.discretize

</div>

## Insert node

Most of the nodes are defined when creating an element by passing the
vertices (x, y coordinates) as the location parameter. It is also to add
a node to elements that already exist via the insert_node method.

<div class="automethod">

anastruct.fem.system.SystemElements.insert_node

</div>


---

# Page: supports.md

# Supports

The following kinds of support conditions are possible.

- hinged (the node is able to rotate, but cannot translate)
- roll (the node is able to rotate and translation is allowed in one
  direction)
- fixed (the node cannot translate and not rotate)
- spring (translation and rotation are allowed but only with a linearly
  increasing resistance)

## add_support_hinged

<div class="automethod">

anastruct.fem.system.SystemElements.add_support_hinged

</div>

### Example

``` python
ss.add_element(location=[5, 1])
ss.add_support_hinged(node_id=[1, 2])
ss.show_structure()
```

![image](img/supports/hinged.png)

## add_support_roll

<div class="automethod">

anastruct.fem.system.SystemElements.add_support_roll

</div>

### Example

``` python
ss.add_element(location=[5, 5])
ss.add_support_roll(node_id=2, direction=1)
ss.add_support_roll(node_id=1, direction=2)
ss.show_structure()
```

![image](img/supports/roll.png)

## add_support_fixed

<div class="automethod">

anastruct.fem.system.SystemElements.add_support_fixed

</div>

### Example

``` python
ss.add_element(location=[0, 2.5])
ss.add_support_fixed(node_id=1)
ss.show_structure()
```

![image](img/supports/fixed.png)

## add_support_spring

### Example

``` python
ss.add_element(location=[5, 5])
ss.add_support_spring(node_id=1, translation=3, k=1000)
ss.add_support_spring(node_id=-1, translation=2, k=1000)
ss.show_structure()
```

![image](img/supports/spring.png)

<div class="automethod">

anastruct.fem.system.SystemElements.add_support_spring

</div>


---

# Page: loads.md

# Loads

anaStruct allows the following loads on a structure. There are loads on
nodes and loads on elements. Element loads are implicitly placed on the
loads and recalculated during post processing.

## Node loads

### Point loads

Point loads are defined in x- and/ or y-direction, or by defining a load
with an angle.

<div class="automethod">

anastruct.fem.system.SystemElements.point_load

</div>

#### Example

``` python
ss.add_element(location=[0, 1])
ss.point_load(ss.id_last_node, Fx=10, rotation=45)
ss.show_structure()
```

![image](img/loads/point.png)

### Bending moments

Moment loads apply a rotational force on the nodes.

<div class="automethod">

anastruct.fem.system.SystemElements.moment_load

</div>

#### Example

``` python
ss.add_element([5, 0])
ss.moment_load(node_id=ss.id_last_node, Ty=20)
ss.show_structure()
```

![image](img/loads/moment.png)

## Element loads

Q-loads are distributed loads. They can act perpendicular to the
elements direction, parallel to the elements direction, and in global x
and y directions.

### q-loads

<div class="automethod">

anastruct.fem.system.SystemElements.q_load

</div>

#### Example

``` python
ss.add_element([5, 0])
ss.q_load(q=-1, element_id=ss.id_last_element, direction='element')
ss.show_structure()
```

![image](img/loads/q-load.png)

## Remove loads

<div class="automethod">

anastruct.fem.system.SystemElements.remove_loads

</div>


---

# Page: plotting.md

# Plotting

The SystemElements object implements several plotting methods for
retrieving standard plotting results. Every plotting method has got the
same parameters. The plotter is based on a Matplotlib backend and it is
possible to get the figure and do modifications of your own. The x and y
coordinates of the model should all be positive value for the plotter to
work properly.

Note that plotting capabilities do require that anaStruct be installed
with the "plot" sub-module (e.g. <span class="title-ref">pip install
anastruct\[plot\]</span> )

## Structure

<div class="automethod">

anastruct.fem.system.SystemElements.show_structure

</div>

## Bending moments

<div class="automethod">

anastruct.fem.system.SystemElements.show_bending_moment

</div>

## Axial forces

<div class="automethod">

anastruct.fem.system.SystemElements.show_axial_force

</div>

## Shear forces

<div class="automethod">

anastruct.fem.system.SystemElements.show_shear_force

</div>

## Reaction forces

<div class="automethod">

anastruct.fem.system.SystemElements.show_reaction_force

</div>

## Displacements

<div class="automethod">

anastruct.fem.system.SystemElements.show_displacement

</div>

## Save figure

When the <span class="title-ref">show</span> parameter is set to
<span class="title-ref">False</span> a Matplotlib figure is returned and
the figure can be saved with proper titles.

``` python
from anastruct import SystemElements
import numpy as np
import matplotlib.pyplot as plt

x = np.arange(0, 10)
y = np.sin(x)

ss = SystemElements()
ss.add_element_grid(x, y)
ss.add_support_hinged(node_id=[1, -1])

fig = ss.show_structure(show=False)
plt.title('A sine wave')
plt.savefig('my-figure.png')
```

![image](img/plotting/my-figure.png)


---

# Page: calculation.md

# Calculation

Once all the elements, supports and loads are in place, solving the
calculation is as easy as calling the
<span class="title-ref">solve</span> method.

<div class="automethod">

anastruct.fem.system.SystemElements.solve

</div>

## Non linear

The model will automatically do a non linear calculation if there are
non linear nodes present in the SystemElements state. You can however
force the model to do a linear calculation with the
<span class="title-ref">force_linear</span> parameter.

## Geometrical non linear

To start a geometrical non linear calculation you'll need to set the
<span class="title-ref">geometrical_non_linear</span> to True. It is
also wise to pass a <span class="title-ref">discretize_kwargs</span>
dictionary.

``` python
ss.solve(geometrical_non_linear=True, discretize_kwargs=dict(n=20))
```

With this dictionary you can set the amount of discretization elements
generated during the geometrical non linear calculation. This
calculation is an approximation and gets more accurate with more
discretization elements.


---

# Page: loadcases.md

# Load cases and load combinations

## Load cases

You can group different loads in a single load case and add these to a
SystemElements object. Let's look at an example. First we create a frame
girder.

``` python
from anastruct import SystemElements
from anastruct import LoadCase, LoadCombination
import numpy as np

ss = SystemElements()
height = 10

x = np.cumsum([0, 4, 7, 7, 4])
y = np.zeros(x.shape)
x = np.append(x, x[::-1])
y = np.append(y, y + height)

ss.add_element_grid(x, y)
ss.add_element([[0, 0], [0, height]])
ss.add_element([[4, 0], [4, height]])
ss.add_element([[11, 0], [11, height]])
ss.add_element([[18, 0], [18, height]])
ss.add_support_hinged([1, 5])
ss.show_structure()
```

![image](img/loadcase/structure.png)

Now we can add a loadcase for all the wind loads.

``` python
lc_wind = LoadCase('wind')
lc_wind.q_load(q=-1, element_id=[10, 11, 12, 13, 5])

print(lc_wind)
```

**output** :

    Loadcase wind:
    {'q_load-1': {'direction': 'element',
                  'element_id': [10, 11, 12, 13, 5],
                  'q': -1}}

And apply to the load case to our system.

``` python
# add the load case to the SystemElements object
ss.apply_load_case(lc_wind)
ss.show_structure()
```

![image](img/loadcase/lcwind.png)

## Load combinations

We can also combine load cases in a load combination with the
<span class="title-ref">LoadCombination</span> class. First remove the
previous load case from the system, create a
<span class="title-ref">LoadCombination</span> object and add the
<span class="title-ref">LoadCase</span> objects to the
<span class="title-ref">LoadCombination</span> object.

``` python
# reset the structure
ss.remove_loads()


# create another load case
lc_cables = LoadCase('cables')
lc_cables.point_load(node_id=[2, 3, 4], Fy=-100)

combination = LoadCombination('ULS')
combination.add_load_case(lc_wind, 1.5)
combination.add_load_case(lc_cables, factor=1.2)
```

Now we can make a separate calculation for every load case and for the
whole load combination. We solve the combination by calling the
<span class="title-ref">solve</span> method and passing our
<span class="title-ref">SystemElements</span> model. The
<span class="title-ref">solve</span> method returns a dictionary where
the keys are the load cases and the values are the unique
<span class="title-ref">SystemElement</span> objects for every load
case. There is also a key <span class="title-ref">combination</span> in
the results dictionary.

``` python
results = combination.solve(ss)

for k, ss in results.items():
    results[k].show_structure()
    results[k].show_displacement(show=False)
    plt.title(k)
    plt.show()
```

**Load case wind**

![image](img/loadcase/lc_wind_structure.png)

![image](img/loadcase/lc_wind_displa.png)

**Load case cables**

![image](img/loadcase/lc_cables_structure.png)

![image](img/loadcase/lc_cables_displa.png)

**Combination**

![image](img/loadcase/combi.png)

## Load case class

<div class="autoclass" members="">

anastruct.fem.util.load.LoadCase

<div class="automethod">

\_\_init\_\_

</div>

</div>

## Load combination class

<div class="autoclass" members="">

anastruct.fem.util.load.LoadCombination

<div class="automethod">

\_\_init\_\_

</div>

</div>


---

# Page: post_processing.md

# Post processing

Besides plotting the result, it is also possible to query numerical
results. We'll go through them with a simple example.

``` python
from anastruct import SystemElements
import matplotlib.pyplot as plt
import numpy as np

ss = SystemElements()
element_type = 'truss'

# create triangles
x = np.arange(1, 10) * np.pi
y = np.cos(x)
y -= y.min()
ss.add_element_grid(x, y, element_type=element_type)

# add top girder
ss.add_element_grid(x[1:-1][::2], np.ones(x.shape) * y.max(), element_type=element_type)

# add bottom girder
ss.add_element_grid(x[::2], np.ones(x.shape) * y.min(), element_type=element_type)

# supports
ss.add_support_hinged(1)
ss.add_support_roll(-1, 2)

# loads
ss.point_load(node_id=np.arange(2, 9, 2), Fy=-100)

ss.solve()
ss.show_structure()
```

![image](img/post_processing/bridge.png)

## Node results system

<div class="automethod">

anastruct.fem.system.SystemElements.get_node_results_system

</div>

### Example

We can use this method to query the reaction forces of the supports.

``` python
print(ss.get_node_results_system(node_id=1)['Fy'], ss.get_node_results_system(node_id=-1)['Fy'])
```

**output** :

    199.9999963370603 200.00000366293816

## Node displacements

<div class="automethod">

anastruct.fem.system.SystemElements.get_node_displacements

</div>

### Example

We can also query node displacements on a node level (So not opposite,
as with the system node results.) To get the maximum displacements at
node 5 (the middle of the girder) we write.

``` python
print(ss.get_node_displacements(node_id=5))
```

**output** :

    {'id': 5, 'ux': 0.25637068208810526, 'uy': -2.129555426623823, 'phi_y': 7.11561178433554e-09}

## Range of node displacements

<div class="automethod">

anastruct.fem.system.SystemElements.get_node_result_range

</div>

### Example

To get the deflection of all nodes in the girder, we use the
<span class="title-ref">get_node_result_range</span> method.

``` python
deflection = ss.get_node_result_range('uy')
print(deflection)
plt.plot(deflection)
plt.show()
```

**output** :

    [-0.0, -0.8704241688181067, -1.5321803865868588, -1.9886711039126856, -2.129555426623823, -1.9886710728856773, -1.5321805004461058, -0.8704239570876975, -0.0]

![image](img/post_processing/deflection.png)

## Element results

<div class="automethod">

anastruct.fem.system.SystemElements.get_element_results

</div>

### Example

Axial force, shear force and extension are properties of the elements
and not of the nodes. To get this information, we need to query the
results from the elements.

Let's find the value of the maximum axial compression force, which is in
element 10.

``` python
print(ss.get_element_results(element_id=10)['N'])
```

**output** :

    -417.395490645013

## Range of element results

<div class="automethod">

anastruct.fem.system.SystemElements.get_element_result_range

</div>

### Example

We can of course think of a structure where we do not know where the
maximum axial compression force will occur. So let's check if our
assumption is correct and that the maximum force is indeed in element
10.

We query all the axial forces. The returned item is an ordered list.
Because Python starts counting from zero, and our elements start
counting from one, we'll need to add one to get the right element. Here
we'll see that the minimum force (compression is negative) is indeed in
element 10.

``` python
print(np.argmin(ss.get_element_result_range('axial')) + 1)
```

**output** :

    10


---

# Page: element_node_interaction.md

# Element/ node interaction

Once you structures will get more and more complex, it will become
harder to keep count of element id and node ids. The
<span class="title-ref">SystemElements</span> class therefore has
several methods that help you:

- Find a node id based on a x- and y-coordinate
- Find the nearest node id based on a x- and y-coordinate
- Get all the coordinates of all nodes.

## Find node id based on coordinates

<div class="automethod">

anastruct.fem.system.SystemElements.find_node_id

</div>

## Find nearest node id based on coordinates

<div class="automethod">

anastruct.fem.system.SystemElements.nearest_node

</div>

## Query node coordinates

<div class="automethod">

anastruct.fem.system.SystemElements.nodes_range

</div>


---

# Page: vertex.md

# Vertex

Besides coordinates as a list such as <span class="title-ref">\[\[x1,
y1\], \[x2, y2\]\]</span> anaStruct also has a utility node class called
<span class="title-ref">Vertex</span> Objects from this class can used
to model elements and allow simple arithmetic on coordinates. Modelling
with <span class="title-ref">Vertex</span> objects can make it easier to
model structures.

``` python
from anastruct import SystemElements, Vertex

point_1 = Vertex(0, 0)
point_2 = point_1 + [10, 0]
point_3 = point_2 + [-5, 5]

ss = SystemElements()
ss.add_element([point_1, point_2])
ss.add_element(point_3)
ss.add_element(point_1)

ss.show_structure()
```

![image](img/vertex/triangle.png)


---

# Page: saving.md

# Saving

What do you need to save? You've got a script that represents your
model. Just run it!

If you do need to save a model, you can save it with standard python
object pickling.

``` python
import pickle
from anastruct import SystemElements

ss = SystemElements()

# save
with open('my_structure.pkl', 'wb') as f:
    pickle.dump(ss, f)

# load
with open('my_structure.pkl', 'rb') as f:
    ss = pickle.load(f)
```


---

# Page: examples.md

# Examples

Examples below a side variety of the structures which aim to show
capabilities of the package. The same as any other packages, anaStruct
should be called and imported.

``` python
import anastruct as anas
```

And for a mater of minimalism and making calls and coding more
efficient, different classes can be called separately.

``` python
anas.LoadCase
anas.LoadCombination
anas.SystemElements
anas.Vertex
```

## Simple example - Truss

``` python
ss = SystemElements(EA=5000)
ss.add_truss_element(location=[[0, 0], [0, 5]])
ss.add_truss_element(location=[[0, 5], [5, 5]])
ss.add_truss_element(location=[[5, 5], [5, 0]])
ss.add_truss_element(location=[[0, 0], [5, 5]], EA=5000 * math.sqrt(2))

ss.add_support_hinged(node_id=1)
ss.add_support_hinged(node_id=4)

ss.point_load(Fx=10, node_id=2)

ss.solve()
ss.show_structure()
ss.show_reaction_force()
ss.show_axial_force()
ss.show_displacement(factor=10)
```

![image](img/examples/truss_struct.png)

![image](img/examples/truss_react.png)

![image](img/examples/truss_axial.png)

![image](img/examples/truss_displa.png)

# Intermediate

``` python
from anastruct import SystemElements
import numpy as np

ss = SystemElements()
element_type = 'truss'

# Create 2 towers
width = 6
span = 30
k = 5e3

# create triangles
y = np.arange(1, 10) * np.pi
x = np.cos(y) * width * 0.5
x -= x.min()

for length in [0, span]:
    x_left_column = np.ones(y[::2].shape) * x.min() + length
    x_right_column = np.ones(y[::2].shape[0] + 1) * x.max() + length

    # add triangles
    ss.add_element_grid(x + length, y, element_type=element_type)
    # add vertical elements
    ss.add_element_grid(x_left_column, y[::2], element_type=element_type)
    ss.add_element_grid(x_right_column, np.r_[y[0], y[1::2], y[-1]], element_type=element_type)

    ss.add_support_spring(
        node_id=ss.find_node_id(vertex=[x_left_column[0], y[0]]),
        translation=2,
        k=k)
    ss.add_support_spring(
        node_id=ss.find_node_id(vertex=[x_right_column[0], y[0]]),
        translation=2,
        k=k)

# add top girder
ss.add_element_grid([0, width, span, span + width], np.ones(4) * y.max(), EI=10e3)

# Add stability elements at the bottom.
ss.add_truss_element([[0, y.min()], [width, y.min()]])
ss.add_truss_element([[span, y.min()], [span + width, y.min()]])

for el in ss.element_map.values():
    # apply wind load on elements that are vertical
    if np.isclose(np.sin(el.angle), 1):
        ss.q_load(
            q=1,
            element_id=el.id,
            direction='x'
        )

ss.show_structure()
ss.solve()
ss.show_displacement(factor=2)
ss.show_bending_moment()
```

![image](img/examples/tower_bridge_struct.png)

![image](img/examples/tower_bridge_displa.png)

![image](img/examples/tower_bridge_moment.png)

# Advanced

Take a look at this blog post. Here anaStruct was used to do a non
linear water accumulation analysis. [Water accumulation blog
post](https://www.ritchievink.com/blog/2017/08/23/a-nonlinear-water-accumulation-analysis-in-python/).

``` python
# import dependencies
import matplotlib.pyplot as plt 
from anastruct.basic import converge
from anastruct.material.profile import HEA, IPE
from anastruct.fem.system import SystemElements, Vertex
from anastruct.material.units import to_kNm2, to_kN

# constants
E = 2.1e5  # Construction steels Young's modulus
b = 5  # c.t.c distance portals
q_water = 10 

# axes height levels
h_1 = 0
h_2 = 0.258
h_3 = 0.046
h_4 = 0.274
h_5 = 0.032
h_6 = 0.15

# beam spans
span_1 = span_2 = 21.9
span_3 = 8.9

# Vertices at the axes
p1 = Vertex(0, h_1)
p2 = Vertex(span_1 * 0.5, h_2)
p3 = Vertex(span_1, h_3)
p4 = Vertex(span_1 + span_2 * 0.5, h_4)
p5 = Vertex(span_1 + span_2, h_5)
p6 = Vertex(span_1 + span_2 + span_3, h_6)

def structure():
    """
    Build the structure from left to right, starting at axis 1.

    variables:
    EA = Young's modulus * Area
    EI = Young's modulus * moment of Inertia
    g = Weight [kN/ m]
    elements = reference of the element id's that were created
    dl = c.t.c distance different nodes.
    """

    dl = 0.2


    ## SPAN 1 AND 2

    # The elements between axis 1 and 3 are an IPE 450 member.
    EA = to_kN(E * IPE[450]['A'])  # Y
    EI = to_kNm2(E * IPE[450]["Iy"])
    g = IPE[450]['G'] / 100

    # New system.
    ss = SystemElements(mesh=3)

    # span 1
    first = dict(
        spring={1: 9e3}, 
        mp={1: 70},
    )

    elements = ss.add_multiple_elements(location=[p1, p2], dl=dl, first=first, EA=EA, EI=EI, g=g)
    elements += ss.add_multiple_elements(location=p3, dl=dl, EA=EA, EI=EI, g=g)

    # span 2
    first = dict(
        spring={1: 40e3},
        mp={1: 240}
    )
    elements += ss.add_multiple_elements(location=p4, dl=dl, first=first, EA=EA, EI=EI, g=g)
    elements += ss.add_multiple_elements(location=p5, dl=dl, EA=EA, EI=EI, g=g)


    ## SPAN 3

    # span 3
    # different IPE
    g = IPE[240]['G'] / 100
    EA = to_kN(E * IPE[240]['A'])
    EI = to_kNm2(E * IPE[240]["Iy"])
    first = dict(
        spring={1: 15e3}, 
        mp={1: 25},
    )

    elements += ss.add_multiple_elements(location=p6, first=first, dl=dl, EA=EA, EI=EI, g=g)

    # Add a dead load of -2 kN/m to all elements.
    ss.q_load(-2, elements, direction="y")


    ## COLUMNS

    # column height
    h = 7.2

    # left column
    EA = to_kN(E * IPE[220]['A'])
    EI = to_kNm2(E * HEA[220]["Iy"])
    left = ss.add_element([[0, 0], [0, -h]], EA=EA, EI=EI)

    # right column
    EA = to_kN(E * IPE[180]['A'])
    EI = to_kNm2(E * HEA[180]["Iy"])
    right = ss.add_element([p6, Vertex(p6.x, -h)], EA=EA, EI=EI)


    ## SUPPORTS

    # node ids for the support
    id_left = max(ss.element_map[left].node_map.keys())
    id_top_right = min(ss.element_map[right].node_map.keys())
    id_btm_right = max(ss.element_map[right].node_map.keys())

    # Add supports. The location of the supports is defined with the nodes id.
    ss.add_support_hinged((id_left, id_btm_right))

    # Retrieve the node ids at axis 2 and 3
    id_p3 = ss.find_node_id(p3)
    id_p5 = ss.find_node_id(p5)

    ss.add_support_roll(id_top_right, direction=1)

    # Add translational spring supports at axes 2 and 3
    ss.add_support_spring(id_p3, translation=2, k=2e3, roll=True)
    ss.add_support_spring(id_p5, translation=2, k=3e3, roll=True)
    return ss

ss = structure()
ss.show_structure(verbosity=1, scale=0.6)

def water_load(ss, water_height, deflection=None):
    """
    :param ss: (SystemElements) object.
    :param water_height: (flt) Water level.
    :param deflection: (array) Computed deflection.
    :return (flt) The cubic meters of water on the structure
    """

    # The horizontal distance between the nodes.
    dl = np.diff(ss.nodes_range('x'))

    if deflection is None:
        deflection = np.zeros(len(ss.node_map))

    # Height of the nodes
    y = np.array(ss.nodes_range('y'))

    # An array with point loads. 
    # cubic meters * weight water
    force_water = (water_height - y[:-3] - deflection[:-3]) * q_water * b * dl[:-2]

    cubics = 0
    n = force_water.shape[0] 
    for k in ss.node_map:
        if k > n:
            break
        point_load = force_water[k - 1]

        if point_load > 0:
            ss.point_load(k, Fx=0, Fz=-point_load)
            cubics += point_load / q_water

    return cubics

def det_water_height(c, deflection=None):
    """
    :param c: (flt) Cubic meters.
    :param deflection: (array) Node deflection values.
    :return (SystemElement, flt) The structure and the redistributed water level is returned.
    """
    wh = 0.1

    while True:
        ss = structure()
        cubics = water_load(ss, wh, deflection)

        factor = converge(cubics, c)
        if 0.9999 <= factor <= 1.0001:
            return ss, wh

        wh *= factor

cubics = [0]
water_heights = [0]

a = 0
deflection = None
max_water_level = 0

# Iterate from 8 m3 to 15 m3 of water.

for cubic in range(80, 150, 5):  # This loop computes the results per m3 of storaged water.
    wh = 0.05
    lastwh = 0.2
    cubic /= 10

    print(f"Starting analysis of {cubic} m3")

    c = 1
    for _ in range(100):  # This loop redistributes the water until the water level converges.

        # redistribute the water 
        ss, wh = det_water_height(cubic, deflection)

        # Do a non linear calculation!!
        ss.solve(max_iter=100, verbosity=1)
        deflection = ss.get_node_result_range("uy")

        # Some breaking conditions
        if min(deflection) < -1:
            print(min(deflection), "Breaking due to exceeding max deflection")
            break
        if 0.9999 < lastwh / wh < 1.001:
            print(f"Convergence in {c} iterations.")
            cubics.append(cubic)
            water_heights.append(wh)
            break

        lastwh = wh
        c += 1

    if wh > max_water_level:
        max_water_level = wh
    else:
        a += 1
        if a >= 2:
            print("Breaking. Water level isn't rising.")
            break

plt.plot(ss.nodes_range('x')[:-2], [el.bending_moment[0] for el in list(ss.element_map.values())[:-1]])
a = 0
plt.plot([0, p6.x], [a, a], color="black")

c = "red"
a = 240
plt.plot([p3.x - 5, p3.x + 5], [a, a], color=c)
a = 25
plt.plot([p5.x - 5, p5.x + 5], [a, a], color=c)
a = 70
plt.plot([p1.x - 5, p1.x + 5], [a, a], color=c)

plt.ylabel("Bending moment [kNm]")
plt.xlabel("Span [m]")
plt.show()

plt.plot(ss.nodes_range('x')[:-2], ss.nodes_range('y')[:-2])
plt.plot(ss.nodes_range('x')[:-2], [a + b for a, b in zip(ss.nodes_range('y')[:-2], ss.get_node_result_range("uy")[:-2])])

plt.ylabel("Height level roof when accumulating [m]")
plt.xlabel("Span [m]")
plt.show()
```

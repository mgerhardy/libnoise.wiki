[[images/libnoise.png]]

# Example: Perlin worms

[![Screenshot](examples/worms/images/thumbs/wormscreen.jpg)](examples/worms/images/wormscreen.png)

Normally, libnoise is used to generate procedural textures and terrain.
This page demonstrates an unusual application of libnoise to render and
animate worm-like creatures in real time.

To see this program in action, [download the example
sources](downloads/examples.zip) (43 KB) and compile <span
class="code">worms.cpp</span>.

To run this program, you'll also need [OpenGL
1.1](http://www.opengl.org/) (or better), and
[GLUT](http://www.opengl.org/resources/libraries/glut), a windowing
toolkit for OpenGL.

The worms source code is released under the terms of the [GNU General
Public License](downloads/gpl/COPYING.txt).

## Keyboard Controls

  ----- -----------------------------------------------------------
  Esc   Exits the program.
  Q     Increase the number of worms by one (maximum 1024)
  A     Decrease the number of worms by one
  W     Increase the number of worm segments by one (maximum 256)
  S     Decrease the number of worm segments by one
  E     Increase the worms' speed
  D     Decrease the worms' speed
  R     Increase the lateral (thrashing) speed of the worms
  F     Decrease the lateral (thrashing) speed of the worms
  T     Increase the worms' thickness
  G     Decrease the worms' thickness
  Y     Increase the worms' "twistiness"
  H     Decrease the worms' "twistiness"
  ----- -----------------------------------------------------------

## How this program works

### Rendering the worms

This program creates a worm object for each worm to render. Each object
is instantiated from a <span class="code">Worm</span> class with the
following properties:

-   It has a three-[octave](glossary)
    [Perlin-noise](glossary) module. It
    uses the [coherent-noise](glossary)
    values from this module to shape the worm's body.
-   It stores the position of a *lookup line segment* that it uses to
    retrieve the
    [coherent-noise](glossary) values
    from its
    [Perlin-noise](glossary) module.
-   It has a unique seed value for its
    [Perlin-noise](glossary) module so that
    each worm's shape differs from the others.
-   It can render itself to the program window by calling the
    appropriate OpenGL functions.

A worm is divided into several *worm segments* of constant length. A
worm object generates
[coherent-noise](glossary) values from
its [Perlin-noise](glossary) module to
determine the angles of each segment. It generates these values along
its lookup line segment. Refer to the following diagram:

![Lookup line segment within a Perlin-noise module](examples/worms/images/cube.png)

Note that this line segment is parallel to the *x* axis.

Referring to the above diagram, the
[coherent-noise](glossary) values
generated along this line segment look like this:

![Coherent noise from the lookup line segment](examples/worms/images/noisebar.png)

A worm object divides this line segment into *n* discrete values, where
*n* is the number of worm segments. It sets the angle of its *head
segment* using the
[coherent-noise](glossary) value from the
leftmost position of the line segment. It sets the angle of the next
worm segment using the value from the next position, and so on.

![Lookup line segment divided into discrete
values](examples/worms/images/noisebar1.png)

A worm object draws each worm segment off of the previous worm segment,
forming a chain of worm segments. Refer to the following diagram.

![Rendered worm](examples/worms/images/worm1.png)

In the above diagram, the segment with the block is the head segment.

### Animating the Worms

After a worm object renders itself, it moves its lookup line segment by
a small constant amount in the *x*, *y*, and *z* directions. Because
these [coherent-noise](glossary) values
are very similar to the previous values, the worm will slightly change
its position on the next frame.

The following list of images show three frames of the worm. After each
frame, the lookup line segment moves in the positive *y* direction:

-   Frame 1\
    ![Frame 1 of worm](examples/worms/images/wormnoise1.png)
-   Frame 2\
    ![Frame 2 of worm](examples/worms/images/wormnoise2.png)
-   Frame 3\
    ![Frame 3 of worm](examples/worms/images/wormnoise3.png)

Once again, the segment with the block is the head segment.

### Moving the Worms

After each frame, the worm object moves its head segment by a short
distance along a vector with an angle opposite the angle of the head
segment. Also, it shifts its lookup line segment a short distance in the
negative *x* direction, which propagates the previous
[coherent-noise](glossary) values over to
subsequent worm segments. This causes the worms to exhibit a
"slithering" effect.

© 2003-2005 Jason Bevins

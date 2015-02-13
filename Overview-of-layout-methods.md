# Intro

### Element size

Some layouts allow the elements to determine their size. Others layouts try to take over the sizing, but generally allow for a minimum width/height to be set. Other attributes are flex, pack, and alignment.

### Examples

* Java - http://docs.oracle.com/javase/tutorial/uiswing/layout/visual.html
* Qt - http://qt-project.org/doc/qt-4.8/layout.html
* wx - http://qt-project.org/doc/qt-4.8/layout.html
* xul - https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XUL/Tutorial/Grids


### Widget or not

A layout could be a container widget. Or just something that is associated with a widget ... Layouts should allow other layouts as elements.


# Layout methods in widget toolkits

### Free layout (wx, Qt)

Absolute positioning

### Constrained layout (ENAML)

Using a complex syntax (at least on first view) one has a great flexibility to define layouts. ENAML also has vbox and hbox layout for convenience.

### Flow layout (Java)

Places elements horizontally until it no longer fits, in which case it goes to the next "line".

### Border layout (Java)

Has 5 spaces: 1 center and the 4 borders. The center element gets as much space as possible, reducing the borders to their minimal size.

### Box layout (Java, Qt, xul)

Place elements either vertically or horizontally, dividing the available space equally among the elements, subject to elements that need more space. May also use an alignment property of elements instead of making each element take up the full width/height. This is only done if the maximum width is too small. And in some implementation also if the alignments are not all equal.

Can also add empty space (Filler in Java, spacing in Qt).

On Qt, there is also the stretch parameter (flex in xul), used to influence the relative space of each element. In xul, the pack parameter defines alignment of the batch when the container is larger than the combined max sizes. Xul also has the align parameter for the opposite dimension.

Java also has GroupLayout, which seems to do something similar.

### Grid layout (Java, Qt, xul, etc.)

Very flexible layout in a grid. Elements can occupy one cell, or multiple. Java has a simple GridLayout and a more complex/flexible GridBagLayout.

### Form layout (Qt)

A 2xN grid layout that has labels left and an arbitrary widget on the right.

### Spring layout (Java)

Defines relationships (constraints). It seems similar to Qt's FormLayout, but more flexible. It also seems to do what Qt's BoxLayout can do wit stretch.

### Anchor layout (Qt)

In a free-form layout, elements can be placed relative to each-other via an anchor.

### Visvis method

Each element has a `pos` and a `size`, relative to the parent element. If either is smaller than 1, it represents that value * width/height of the parent element. If a value is smaller than 0, it is the position from the end, or the width/height minus that amount.

### Splitter

Be able to grab the divider between two widgets.

### Dock widgets (Qt)

Like Qt's mainwindow has. Fancy!


# Not really layouts

### Group box (Qt)

To group widgets in a box with a title. Really just a widget; the box needs a layout to organize the children elements.

### Button group (Qt)

To turn all buttons off if one is turned on (for radio buttons)

### Tabs

Tabs can be seen as sort of layout (in z-dimension, sort if). Java has CardLayout. QStackedLayout in Qt. Called deck in xul.



# What can we do in HTML

HTML is historically a flow-oriented layout system. In the old days, tables were used for layout. Then we got `float`, which helped with getting content out of the flow. But still, things are very much flow-oriented. Now there is `display: flex`, which is rather new but looks promising. Also `display: grid`, but that's too novel at this point.

There are essentially two types of layouts: the automatic and the manual layout. Automatic layout's like vbox, hbox and grid need to achieve good sizing of the elements without any user intervention (subject to the rules provides by the user).  It is important that the layout is aware of the minimal size of a widget, so that widgets don't "collapse"; the non-flex elements should get the space they need, and the flex elements the remaining space, subject to their flex factors. 

In manual layouts (like splitter and dock widgets) the elements are manually resized and repositioned by the user. Changes in parents size will simply scale for all elements. In this case the layout does not have to be aware of a minimal sensible size for the elements. Some systems do though, and may prevent the user from making a widget smaller. This can be a feature, but also be annoying.

To implement a free layout:

* `position: absolute`


To implement a flow layout:

* Use `float:left`. Add some css/js to stretch all items to the same height
* Use `display: flex` with `wrap`.

To implement a box layout:

* Use a table -> is frowned upon by css purists, but it works well! Only need a bit of JS to set the % width's/heights of the cells from the flex factors. Only each time an element is added.
* With `display: inline-block` and `whitespace: nowrap`. -> Arg with implicit spaces.
* Use `display: flex` -> still new, does not work on e.g. QtWebkit
* Use `position: absolute` and use JS to position and size all widgets appropriately -> work
* Use a JS lib like Jqueryui, or Jquery-simplegui, or one of the 100ths of others -> :/

To implement a grid layout:

* Use a table
* JS




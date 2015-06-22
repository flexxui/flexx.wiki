# (Functional) Reactive Programming 

### *what is it, and is it a good idea to drive Python GUI's?*

## Introduction

Reactive programming (and Functional Reactive Programming in particular) are "a thing" right now. Lots of fuzz, but its rather unclear what it is. There are several implementations, but many follow different principles, or different aspects of FRP. In this post I try to write up a sort of summary of FRP in general, how it could look in Python, and how it can be useful.

The idea of FRP is around for decades. If it's so great, why is not used everywhere? A [presentation](http://www.cs.ox.ac.uk/ralf.hinze/WG2.8/25/slides/john.pdf) (about pandas3d), explains: poor implementations, not integrated in useful domains, lingering implementation issues, swallows applications (all or nothing proposition), does not always simplify things.


## Resources

### General resources

* http://www.reactivemanifesto.org/ - is a call to make apps "reactive": responsive, resilient, elastic, message driven, asynchronous. The aim is to make apps scale better and have a pleasant user experience even if a system is under stress. No details on what it looks like though. Also the [part on message driven vs message driven](http://www.reactivemanifesto.org/glossary#Message-Driven) is rather vague.
* FRP is rather a buzz word, and [some people say](http://www.dbj.org/2011/01/28/reactive-programming-in-javascript/) it's nothing new.
* [This](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754) provides a useful overview.

### Implementations of FRP

* [Escher (a Julia lib) uses it too](https://shashi.github.io/Escher.jl/reactive.html)
* Shiny is reactive. The have a [lesson on how to use reactivity](http://shiny.rstudio.com/tutorial/lesson6/), with code, and there is an [overview](http://shiny.rstudio.com/articles/reactivity-overview.html).
* pandas3d, a OSS 3D game engine supports FRP. See e.g. http://wiki.science.ru.nl/tfpie/images/0/0c/TFPIE2013_Functional_Reactive_Programming.pdf or http://www.cs.jhu.edu/~roe/padl2014.pdf
* The [Facets](https://github.com/davidmorrill/facets) package claims to be reactive, although it does not adhere to common reactive principles.
* [Trellis](https://pypi.python.org/pypi/Trellis) is a dead project that supports FRP in Python. Builds atop Peak and STM.
* The [Lusmu](https://github.com/akaihola/lusmu) project claims to be reactive, but I think its more dataflow-programming and lazy evaluation (rather than the observer pattern).


## What is it?

Some quotes:

* "Reactive programming is programming with asynchronous data streams"
* Escher: "Reactive programming is a style of talking about event-driven programs in terms of streams of data."

### Signals and streams

A central principle of RP seems to be that different components in an application (which are possibly distributed on different processes or even machines) communicate with asynchronous messages, and these messages represent streams of data. They are also referred to as *signals*, which have a value that changes over time. An example can be the mouse position, but also the key being pressed, some widget state, or the size of a widged; it can be anything.

Thinking about these things as signals/streams is a bit of a paradigm shift; it does bear similarities with  event-driven principles, but there are some profound differences:

* An event object usually carries several pieces of information. A signal represents one "value" (though this can be a tuple or some sort of structure).
* Events not handled by a component, are usually *propagated* to the parent component. This is usually not the case in RP.
* In RP, signals can be chained and combined easily. Doing so in event-driven needs significant boilerplate code.

### Operations on signals

Thinking of messages are signals, quickly leads to having some sort of *nodes* that operate on the signal, and produce a new signal. Or a node that listens to multiple incoming signals and combines this into a new signal:

    A--->-- D--->--E
           /
    B-->--C

### The *Functional* in FRP

The "Functional" in the term FRP refers to applying functional programming concepts to these signals: e.g. map, reduce, accumulate, filter, etc.

### Caching

In most implementations, nodes cache their value, so that they are not unnecessarily recalculated. Shiny has a great [example](http://shiny.rstudio.com/tutorial/lesson6/) of that. I think this is an important feature, as it easily leads to better performance.

### Automatic downstream notification

In some implementations, when signal A changes, it will automatically update D, and then E. This is also an important feature IMO, because it means a developer does not have to think about all the things that can happen that will require an update to E. It saves callback-spaghetti.

### Automatic binding

Some implementations also allow automatic binding. You just write a function in which you use certain signals, and whenever one of these signals changes, the function is rerun. Shiny is a good example. Escher does not support this. I think this can be a powerful feature, though it might feel a bit too magical. It might also reduce flexibility if there is no manual way to connect nodes (or maybe not, need to look into it more). It saves a developer from specifying callbacks, but I think automatic downstream notification would already help a lot.

### Addressing signals

In Shiny signals seem to be addressed by name. Not sure how this works if apps become big. I see no reason why you cannot address by "signal objects".

### Lifting

Lifting means to r

## What does it look like?

There are several resources (see above) that show what FRP can look like. Here is a sort of summary in Python pseudo-code. The exact API can be different, of course, it's about the general ideas.

### Event driven

Consider an app that fetches data from the web, does a correction on the data, and then displays it. Let's write this out in an event-driven situation (i.e. not RP):

```python
def fetch_data(self, event):  # takes a while
    self._data = query_data_from_the_web(sliderWidget.value())
    show_data(None)  # manually "propagate" the "signal"

def show_data(self, event):
    data = self._data
    if checkBox.value():
        data = apply_correction(data)
    plotWidget.plot(data)

checkBox.connect(show_data)
sliderWidget.connect(fetch_data)
```

### In RP

```python
@react
def fetch_data():  # takes a while
    return query_data_from_the_web(sliderWidget.signal)

@react
def show_data():
    data = fetch_data()  # fetch_data() is a node with signal
    if checkBox.signal:
        data = apply_correction(data)
    plotWidget.plot(data)

checkBox.connect(show_data)
sliderWidget.connect(fetch_data)
fetch_data.connect(show_data.connect)
```

In this example, we have several nodes: the slider, the checkbox, and also the two functions that we defined; they are made a signal by decorating them. These functions do not accept any arguments, because their inputs are simply defined by using signals directly. The return value of these functions signifies their signal (`show_data` is an end-node).

If the checkbox changes: `show_data()` is called, which fetches the signal of `fetch_data`, with would return the cached value, or retrieve a new value if the slider was changed. 

If the slider changes: the `fetch_data` node will notify its downstream nodes (i.e. `show_data`), which will rerun the function, and update the plot.

Note that we manually set-up the connections between all nodes. This can also be done automatically (as in Shiny). 



   
    

widget2.slider.change.connect(callback)
```

You can write (API is purely hypothetical):

    @react
    def _label_text():
         widget1.label.setText('slider value is %1.1f' % widget2.input.slider)
         # or?
         widget1.label.setText('slider value is %1.1f' % widget2.get_input('slider'))

Where the `input` thing is where the magic happens. The function that we wrote here will automatically be called when any of the input that it uses is changed. No more manual binding! This does not seem like a big advantage in this trivial example, but for situations with multiple signals are involved, it can make things much easier to manage. Also, signals can be cascaded, so that things stay responsive even if some parts take a long time:

    @react
     def get_value_takes_long():
        return query_value_on_the_web(widget.get_input('slider'))
    
    @react
     def show_data():
        x =  get_value_takes_long():
        x += widget.get_input('correction')
        widget.show(x)


## Conclusions (so far)

A good reactive system has at least these features:

* Signals must retain their last value to avoid recalculation.
* A signal changing value should automatically propagate the change down the chain. This avoids having to setup a spaghetti of callbacks.

What we need for binding (any of these):

* Binding means "call me when the signal that I bind to changes".
* Implicit binding (optional). Very convenient, though a bit magical and maybe less flexible.
* Explicit binding of a callback/signal to multiple signals at the same time. (e.g. Facets allows this too)
* Hybrid: allow auto-binding, but also unbinding and manual rebinding.

More ideas:

* Signal input type checking like traits/props. Not a FRP thing, but seems to make sense.


### Issues and questions

* How does this work in more dynamic systems? E.g. a GUI application where the hierarchy of widgets may change, how would something like `x = widget.parent.get_signal('foo')` be handled? If the parent changes, you want the reactive function to be unregistered automatically. Can this even be done? Maybe this is what the manifesto means with that message driven focusses on  producers delivering events to consumers: a child should not listen to its parent, a parent should push to its child.
* In Shiny signals are identified by a name. How are name clashes avoided in larger apps? Is there some sort of context or namespace?


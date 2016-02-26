See also http://stromberg.dnsalias.org/~strombrg/pybrowser/python-browser.html

I think the most notable distinction with all of the below is that in pyscript you can do `py2js(foo)`, and you get JS code that you can use anywhere. Most other python-to-js solutions require some sort of library and may depend on jquery and other deps.

## PyJS

http://pyjs.org
* Similar to PyScript, PyJS has a transpiler that is implemented in Python by walking the AST tree.
* Although PyJS uses its own ast parser (not the one that comes with Python).
* PyJS tries to be more like real Python, making special classes for everything. A list is *not* an array. This makes interfacing with other JS code harder. PyScript is "lighter" in the sense that its a way to write JS with a Python syntax; lists are arrays, dicts are objects.
* The JavaScript produced by PyJS is not particularly easy to read.
* PyJS produces bloated HTML output. Flexx can produce a single file.
* PyJS does browser detection rather than feature detection.

Flexx vs PyJS:

* PyJS uses ajax to communicate between browser and Python (`flexx.app` uses a websocket).
* PyJS also has a sort of webruntime thing.
* PyJS translates a whole script to standalone HTML/JS. Flexx allows one to write a (real) Python script (which runs at the server), and mix in PyScript code that is executed at the client. If written in the right way, the app can be exported to standalone HTML. In other words: Flexx is a Python gui toolkit, PyJS is not.

## Transcript

https://github.com/JdeH/Transcrypt

Most similar to PyScript. Also uses ast module. Constrained to one Python version. Supports multiple inheritance.

## Batavia

https://github.com/pybee/batavia

* Runs Python bytecode in a a VM in JS.
* Is slow, but may become fast when the VM gets implemented in asm.js
* Interacting with JS is not trivial.

## RapydScript

http://rapydscript.pyjeon.com/

* pre-compiler for JavaScript
* Rapydscript is not valid Python syntax, making it harder to embed in Python scripts.
* Rapydscript is implemented in JS rather than Python.


## py2js

https://github.com/mattpap/py2js

* PyScript started out with more or less this code.
* PyScript is more JS-like. No boxing to create more real Python objects.
* Abandoned

----

## Brython

http://www.brython.info/

* Brython is implemented in JavaScript.
* You cannot do `[].push(x)`, but interaction with real JS objects seems smooth. Not sure if this is because a list is really an array, or because there is some smart automatic boxing/unboxing.

## Skulpt

http://skulpt.org

* Skulpt is implemented in JavaScript.
* Skulpt list is not an array. 

Not sure about the exact differences in approach between Brython and Skulpt.

## PypyJS

http://pypyjs.org/

Take pypy code, compile using LLVM, export to ASM.js via Emscriptem.


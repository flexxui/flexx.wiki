## High level

* Target 3.3 for most subpackages, 2.7+ for a few others
* Target Pypy and Jython as well (can we?)
* Subpackages don't get imported unless needed
* Subpackages should be as independent as possible
* Subpackages can rely on `zoof.util`, via `from ..util.x import y`

## Topical

* Properties where they make sense. Or traitlets?
* Methods should have a verb as the first word
* Enums as class members created with `STATUS = create_enum('PENDING', 'CONNECTED', 'CLOSED')`
* Avoid meta classes and other overly-fancy features
* Docstring in numpy or google format?

## Syntax

* Use flake8 with a few exceptions
* ClassName.property_name






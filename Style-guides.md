## Syntax

* Use flake8 with a few exceptions
* ClassName.property_name
* Methods should have a verb as the first word

## Topical

* Properties where they make sense
* Enums as class members created with `STATUS = create_enum('PENDING', 'CONNECTED', 'CLOSED')`

## High level

* Subpackages don't get imported unless needed
* Subpackages should be as independent as possible
* Subpackages can rely on `zoof.util`, via `from ..util.x import y`



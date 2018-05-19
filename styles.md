# Rules

TOC:
* [display](#display)
* [position](#position)

## `display`

### Syntax
The valid options for `display` are `block` and `none`

### Behavior
Determines how the element is displayed, if `display` is `block`, then it is displayed normally, otherwise it becomes invisible, and does not affect flow.

***

## `position`

### Syntax
The valid options for `position` are `relative` and `absolute`

### Behavior
Determines how the element should interact with document flow, if `position` is `relative`, then it will follow the normal flow; however, if `position` is `absolute`, then it will ignore all flow.

***

## `background`

This property applies only to drawing _images_, if you wish to set a background _color_, refer to [background-color](#background-color)

### Syntax
The syntax for `background` is `background: url(path/to/image)`

### Behavior
Background will display an image instead of displaying text.

**NOTE:** If `background` is present, any text that the element would have contained will not render.

***
## `background-color`



# Psuedo-Selectors

## `:nth-child(An + B)`

### Behavior
Matches elements whose numeric position in a series of siblings matches the given pattern.

### Notation
`An+B`: Represents elements whose numeric position in a series of siblings matches the pattern `An+B`, for every positive integer or zero value of `n`. The index of the first element is 1. The values `A` and `B` must both be integers (or zero).
Table Of Contents:
* [Colors](#colors)
* [Rules](#rules)
    * [display](#display)
    * [position](#position)
    * [content](#content)
    * [background](#background)
    * [background-position](#background-position)
    * [background-color](#background-color)
    * [color](#color)
    * [width](#width)
    * [height](#height)
    * [text-align](#text-align)
    * [padding](#padding)
    * [line-height](#line-height)
    * [top](#top)
    * [bottom](#bottom)
    * [left](#left)
    * [right](#right)
    * [flex](#flex)
* [Psuedo-Selectors](#psuedo-selectors)
    * [:nth-child(An + B)](#nth-childan--b)
* [Value Types](#value-types)
    * [Number](#number)
    * [Align](#align)

# Colors

To define custom colors for use, create a ruleset with selector `colors`

Then for each color you wish to define, specify it as a variable rule. That is, a rule in the form `--color: #012345;`

### Example

    colors {
        --white:     #c8d6e5;
        --gray:      #576574;
        --lightGray: #8395a7;
        --purple:    #5f27cd;
        --blue:      #341f97;
        --red:       #ee5253;
        --black:     #222f3e;

        --yellow:    #dede6c;
        --green:     #57a64e;
    }

# Rules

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

## `content`

### Syntax
The syntax for `content` is `content: "text"`

### Behavior
Content will change the contents of the element to `text`

***

## `background`

This property applies only to drawing _images_, if you wish to set a background _color_, refer to [background-color](#background-color)

### Syntax
The syntax for `background` is `background: url(path/to/image)`

### Behavior
`background` will display an image instead of displaying text.

**NOTE:** If `background` is present, any text that the element would have contained will not render.

***

## `background-position`

### Syntax
The valid options for `background-position` are `left`, `center`, and `right`

### Behavior
`background-position` will reposition a [background](#background)

***

## `background-color`

### Syntax
The syntax for `background` is `background-color: color`

### Behavior
`background-color` will set the background color to `color`, where `color` is a color from the defined [colors](#colors)

***

## `color`

### Syntax
The syntax for `color` is `color: color`

### Behavior
`color` will set the text color to `color`, where `color` is a color from the defined [colors](#colors)

***

## `width`

### Syntax
The syntax for `width` is `width: num`, where num is a [number](#number)

### Behavior
`width` will set the width to the given value


***

## `height`

### Syntax
The syntax for `height` is `height: num`, where num is a [number](#number)

### Behavior
`height` will set the width to the given value

***

## `text-align`

### Syntax
The syntax for `text-align` is `text-align: align`, where align is a [valid align value](#align)

### Behavior
`text-align` will change the position that text is rendered

***

## `padding`

### Syntax
The syntax for `padding` is `padding: top [right [bottom [left]]]`, where each value is a [number](#number).

### Behavior
For each of the defined side values, `padding` will add an extra amount of black space between that side and the element content.

If bottom is not given, bottom will inherit top's value.
If left is not given, left will inherit right's value.
If right is not given, right will inherit top's value.

***

## `line-height`

### Syntax
The syntax for `line-height` is `line-height: num` where `num` is a [number](#number).

### Behavior
`line-height` will change the height of one line of text.

***

## `top`

### Syntax
The syntax for `top` is `top: num`, where each num is a [number](#number)

### Behavior
`top` will position the element `num` down from it's normal flow position's top side. `top` and `bottom` are mutually exclusive.

***

## `bottom`

### Syntax
The syntax for `bottom` is `bottom: num`, where each num is a [number](#number)

### Behavior
`bottom` will position the element `num` up from it's normal flow position's bottom side. `top` and `bottom` are mutually exclusive.

***

## `left`

### Syntax
The syntax for `left` is `left: num`, where each num is a [number](#number)

### Behavior
`left` will position the element `num` right from it's normal flow position's left side. `left` and `right` are mutually exclusive.

***

## `right`

### Syntax
The syntax for `right` is `right: num`, where each num is a [number](#number)

### Behavior
`right` will position the element `num` left from it's normal flow position's right side. `left` and `right` are mutually exclusive.

***

## `flex`

### Syntax
The syntax for `flex` is `flex: flexamount`, where flexamount is a decimal from 0 to 1

### Behavior
If `flex` is present, then the element will take `flexamount * 100` percent of the proportional space left. That is to say, if two elements have `flex: 1` then they will share the remaining space equally. Furthermore, if one element has `flex: 0.5` and the second has `flex: 1`, then the second will take twice as much of the remaining space as the first.
**NOTE:** `flex` only works on `td` elements inside `tr` elements.

***

# Psuedo-Selectors

## `:nth-child(An + B)`

### Behavior
Matches elements whose numeric position in a series of siblings matches the given pattern.

### Notation
`An+B`: Represents elements whose numeric position in a series of siblings matches the pattern `An+B`, for every positive integer or zero value of `n`. The index of the first element is 1. The values `A` and `B` must both be integers (or zero).

# Value Types

## Number

### Syntax
A number is a series of digits, followed by their unit (unless the number is 0, in which case there are no units).

### Units
* `%` - Denotes a percentage, `100%` means the whole dimension
* `px` - Pixels, in terms of computercraft characters
* `rem` - Denotes percentage of remaining space, `100%` means all the rest of the remaining space

## Align

### Syntax
An align value is one of the valid values, `left`, `right`, or `center`
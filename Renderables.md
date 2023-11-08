This page contains all the syntax and properties of every Renderable.

### `ColoredRect` or `Rect`

A standard rectangle.

#### Properties of `Rect`
* `pos`/`position`: The object's position as two expressions
* `size`: The object's size as two expressions
* `color`/`col`: The object's color as four expressions or a hexadecimal color value
* `alignment`/`align`: The object's position alignment

### `RoundedRect`

A rectangle with rounded corners.

#### Properties of `RoundedRect`
* `pos`/`position`: The object's position as two expressions
* `size`: The object's size as two expressions
* `color`/`col`: The object's color as four expressions or a hexadecimal color value
* `alignment`/`align`: The object's position alignment
* `corner_rounding`/`corners`/`rounding`: The radius of the object's rounded corners

### `Text`

A piece of text.

#### Properties of `Text`
* `pos`/`position`: The object's position as two expressions
* `size`: The object's max line width and default font size (in that order) as two expressions
* `color`/`col`: The object's default color as four expressions or a hexadecimal color value
* `alignment`/`align`: The object's position alignment
* `text_alignment`/`text_align`: The text's horizontal alignment; can be `LEFT`, `CENTERED` or `RIGHT`
* `font`: The identifier of the object's default font
* `text`: A list of strings; there is a line break inserted between every item in the list
* `placeholders`: A map/dict of strings; see below

#### Text Placeholders
Texts support so-called **placeholders**. These are a specific syntax used to reference a dynamically calculated value using mathematical expressions. You can use a placeholder in your text by using the following syntax: `{PAD{NAME}}`, where `PAD` can either be removed or a single character, followed by a greater than (`>`) or less than (`<`) symbol to indicate where to apply the padding, followed by a number specifying the target string length. The string the placeholder gets replaced with then gets padded to the desired string length if `PAD` is specified and padding is neccessary. `NAME` must be replaced by a valid placeholder's name.

You can specify a placeholder by adding an entry to the `placeholders` field of your `Text` object. That could look something like this:

```json5
placeholders: {
  NAME: "EXPR"
}
```

You'd need to replace `NAME` with your desired placeholder name and `EXPR` with a valid mathematical expression. For this expression there are additional variables available apart from the default ones:

|Name    |Description                         |
|--------|------------------------------------|
|`day`   |The current day                     |
|`month` |The current month                   |
|`year`  |The current year                    |
|`hour`  |The current hour (in 24 hour format)|
|`minute`|The current minute                  |
|`second`|The current second                  |

(all time-based variables use your computer's time zone)
If you're using this program, the you probably don't only want to view presentations, but also create them. Since there isn't a visual editor for that yet, this page describes the general process of writing a presentation file and explains the format you write them in.

### The basic structure
You can create a new presentation by either using the command `./a_presentation generate file.hjson` (you can replace `file.hjson` with a file path of your choice) or creating a new file in a text/code editor of your choice and creating this basic JSON-layout:

```json5
{
  fonts: {},
  slides: []
}
```

If you're already familiar with JSON, then you may have noticed that there's something wrong with this example: **The quotes on the object names are missing!** And that's because the presentation files don't actually use JSON. Instead, they use **HJSON**, a superset of JSON.

> HJSON is an extension to the JSON syntax intended for easier human-readability and less errors when writing it by hand, allowing you to e.g. add comments to your file or specify object names without using quotes while still supporting all the regular JSON semantics (if you want to know more about it, [check out the project here](https://hjson.github.io/#intro))

If you generated a new presentation instead of writing the basic structure manually, you'll already have a presentation file with one slide containing a square with rounded corners and **a lot of comments**. These comments explain everything in the template and how most stuff works. They will probably contain some info that currently isn't on the wiki, so be sure to read the comments.

### Creating your first slide
*If you've already understood how to create a slide through reading the comments of the template presentation, you can safely skip this part*

Now that you've got the basic structure, let's create our first slide!

To start, we're just going to recreate the template presentation. Begin by adding the following to the `slides`-array:
```json5
{
  fonts: {},
  slides: [
    // New!
    {
      background: [255,255,255],
      content: []
    }
  ]
}
```

What you just added is the **base structure of any slide**. It consists of a *background* (in this case it's just a simple color, but it could also be something else, like an image) and the *content*, an array of **Renderable objects**.

### Renderable objects
Renderable objects are, just as the name implies, *objects that can be rendered onto the screen*. They describe every singular thing that you can draw onto the screen. That could e.g. be a rectangle, an image or a piece of text.

Now, let's add a rectangle with rounded corners to our slide:

```json5
{
  fonts: {},
  slides: [
    {
      background: [255,255,255],
      content: [
        // New!
        {
          type: "RoundedRect",
          pos: "50%;50%",
          size: "10%;10%",
          alignment: "TOP_LEFT",
          color: "#3b3b3b",
          corner_rounding: "2%",
          z: 1
        }
      ]
    }
  ]
}
```

This is quite a lot of new stuff, so let's go over it bit by bit:

The `type` property defines the type of the Renderable object. In this case, it's `RoundedRect`, since we want to have a rectangle with rounded corners.

After that, we have the `pos` property (writing `position` is also possible). This one is a string consisting of two **mathematical expressions** that define the objects position, seperated by a semicolon (more on the expressions later).

Next, there is the `size` property. This is, just like the position, a string consisting of two expressions. Only this time, they define the width and height of the object (or in the case of a `Text` object, the property would define the maximum width of one line of text and the default font size, in that order).

Then, there is the `alignment` property. This one defines a sort of pivot point that defines where the position specified in its property points to on the actual object. An alignment of `TOP_LEFT`, for example, would specify that the position defined by the `pos` property points to the upper left corner of the object, while an alignment of `MID_CENTERED` would make it point to the center of the object. The alignment's value consists of two parts, separated by an underscore: The *vertical* and *horizontal alignment*. The vertical alignment is the first of the two and can be `TOP`, `MID` or `BOTTOM`, while the horizontal alignment can be `LEFT`, `CENTERED` or `RIGHT`. Here are some examples for a full alignment:

`TOP_LEFT` - the top left corner of the object \
`BOTTOM_CENTERED` - the horizontal center of the bottom edge of the object \
`MID_RIGHT` - the vertical center of the right edge of the object \

The alignments shown in this tutorial are always in *screaming snake case*, but they can also be written in *upper camel case* instead. So instead of `MID_LEFT`, you could also write `MidLeft`.
> I personally prefer the screaming snake case variant though, as it distinguishes the alignment from the Renderable types that way.

Now we have the `color` (or `col`) property. Currently, it can be one of two things: A **list of four mathematical expressions**, like the position or size of an object or a **hexadecimal color value**. In this example, we used a hex value for the color (the generatable template uses the four expressions though).

Up to now, we only talked about object properties that every object type has. Now though, we get to a property that is exclusive to the rounded rectangle: The `corner_rounding` (also `corners` or `rounding`) property. \
This property defines the radius of the rounded corners using another mathematical expression.

Lastly there is the optional `z` property. This one defines the *z-index* of the object. \
The z-index defines the object's rendering order if they happen to overlap. This is useful if you, for example, want to use a rectangle as the background for a piece of text. With a z-index, you can ensure that the rectangle is actually behind the text instead of infront of it (if it would be infront of the text object, you wouldn't be able to read it after all). \
You don't necessarily need to set this property yourself. If you chose not to set it yourself, it defaults to 0.

Now that we know what every property does, let's find out why there are mathematical expressions everywhere.

### Mathematical expressions
Before I explain what and how you can do stuff with these mathematical expressions, let me tell you why I decided to use them instead of some other sort of system for animating or defining values.

The reason is actually quite simple: *You can just do more with math.* You want to put your rectangle at a specific position? That's easy. Want to move it too? Also easy. Want to move it *smoothly* with some sort of easing? That's a tiny bit more complicated, but still easier than learning some complex system for easing or interpolating values that e.g. some libraries may use (mathematical expressions are also way easier for me to implement instead of some custom system or library for animation/interpolation).

But that's enough about why there is math. Let's now talk about *how* there is math. \
Using mathematical expressions in presentations is fairly easy. You basically just define the term of a function depending on time as well as the screen width and height. If that sounds way too complicated for you, just imagine it this way:

You basically have a term or expression in which you can use the variables `t`, `w` and `h`. These represent the time since the current slide was switched to in seconds, the screen's width in pixels and the screen's height in pixels respecively. So you could for example use the expression `w` in your position's first expression to make that object's x-position equal to the screen's width. If your alignment would be `TOP_LEFT`, then you couldn't see that object anymore, since it's left edge now begins at the right edge of the screen (so it's basically right outside of the screen). Apart from that, there are also some constants you can use. Currently there are `pi` (referring to the value of the number pi, so approximately `3.14`) and `e` (referring to the value of Euler's number, so approximately `2.72`). Lastly, there are also some functions that can be used. Here is a list of (almost) all currently usable functions:

|Function           |Description                                                  |
|-------------------|-------------------------------------------------------------|
|`sqrt(x)`          |Computes the square root of `x`                              |
|`exp(x)`           |Computes `e^x`                                               |
|`ln(x)`            |Computes the natural log of `x`                              |
|`abs(x)`           |Computes the absolute value of `x`                           |
|`sin(x)`           |Computes the sine of `x`                                     |
|`cos(x)`           |Computes the cosine of `x`                                   |
|`tan(x)`           |Computes the tangent of `x`                                  |
|`asin(x)`          |Computes the inverse of the sine of `x`                      |
|`acos(x)`          |Computes the inverse of the cosine of `x`                    |
|`atan(x)`          |Computes the inverse of the tangent of `x`                   |
|`sinh(x)`          |Computes the hyperbolic sine of `x`                          |
|`cosh(x)`          |Computes the hyperbolic cosine of `x`                        |
|`tanh(x)`          |Computes the hyperbolic tangent of `x`                       |
|`asinh(x)`         |Computes the inverse of the hyperbolic sine of `x`           |
|`acosh(x)`         |Computes the inverse of the hyperbolic cosine of `x`         |
|`atanh(x)`         |Computes the inverse of the hyperbolic tangent of `x`        |
|`floor(x)`         |Computes the integer nearest but less than or equal to `x`   |
|`ceil(x)`          |Computes the integer nearest but bigger than or equal to `x` |
|`round(x)`         |Rounds `x` to the nearest integer                            |
|`signum(x)`        |Computes the sign of `x` (-1 if `x` is negative, otherwise 1)|
|`mod(a,b)`         |Returns `a % b` a.k.a. the remainder of `a / b`              |
|`atan2(y,x)`       |Computes the four quadrant arc tangent of `y` and `x`        |
|`max(x,y,...)`     |Returns the highest of the supplied values                   |
|`min(x,y,...)`     |Returns the lowest of the supplied values                    |
|`clamp(x,min,max)` |Clamps `x` between `min` and `max`                           |
|`isEqual(a,b)`     |Returns 1 if `a` is equal to `b`, otherwise 0                |
|`isLess(a,b)`      |Returns 1 if `a` is less than `b`, otherwise 0               |
|`isGreater(a,b)`   |Returns 1 if `a` is greater than `b`, otherwise 0            |

Lastly, there also are **easing functions**. These are fancy ways of interpolating values in the range of 0 to 1. They need a value in this range as an input and return a different value that is still in this same range. This allows you to do some smooth interpolation of e.g. a position relative to time. If you want to see how these easing functions behave, take a look at [easings.net](https://easings.net). All functions shown on there from `easeInSine` to `easeInOutCirc` are implemented, with one key difference: Instead of having seperate functions for all power-based easings (`easeInQuad`, `easeInCubic`, etc.), there is one singular function called `ease___Pow` (replace the underscores with `In`, `Out` or `InOut`) that not only takes a value in the range of 0 to 1, but also takes a second number that indicates the power that should be applied. This power can also go out of the range of the functions shown on [easings.net](https://easings.net) and can even be fractional, allowing for much more freedom.

And that's almost it! We have now already recreated the template presentation. The only thing that still seems mysterious is that `fonts` field at the root of the document. But don't worry! To explain that, let's add a piece of text to our presentation.

### Texts and Fonts
Adding text is relatively easy. You basically just need to copy-paste the `RoundedRect` object, change it's `type` field to `Text` and change some parameters and fields according to the `Text` object's syntax:

```json5
{
  fonts: {},
  slides: [
    {
      background: [255,255,255],
      content: [
        ...
        // New!
        {
          type: "Text",
          pos: "5%;5%",
          size: "90%;6%",
          alignment: "TOP_LEFT",
          color: "#3b3b3b",
          text_alignment: "LEFT",
          font: "Default",
          text: [ "This is a piece of text!" ],
          z: 1
        }
      ]
    }
  ]
}
```

I won't go over what every property does, you can look at the wiki-page for the `Text`-Renderable for that. What's important to us right now is the `font` property: You see it's value? That's the ID of a font.

By default, the program bundles OpenSans as a default font (hence the identifier "Default"). If you want to use custom fonts though, you're gonna have to import and load them somehow. That's what the `fonts` field is for.

Let's say you have a font called "MyFont" that you want to import. For that, you first need two files: A TTF-file for the font with a regular weight and one with a higher weight.
> Font Weights basically describe the thickness or *boldness* of a font. While a weight of 100 may be really light and thin, a weight of 700 would be pretty bold or thick.


If you now have those two files - let's call them `MyFont-Regular.ttf` and `MyFont-Bold.ttf` - you'd then import them like so:

```json5
{
  fonts: {
    MyFont: [ "MyFont-Regular.ttf", "MyFont-Bold.ttf" ]
  },
  slides: [
    ...
  ]
}
```

Now you can use the font called 'MyFont' in texts!

And that's all there really is to creating presentations! You can look up all the fields of any Renderable on the wiki or find them through trial-and-error using the error messages given to you when viewing your presentation. Have fun!
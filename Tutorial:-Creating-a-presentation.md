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
`ToDo`
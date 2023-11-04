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

The start, we're just going to recreate the template presentation. Start by adding the following to the `slides`-array of the document:
```json5
{
  ...
  slides: [
    
{
      background: [255,255,255],
      content: []
    }
  ]
}
```

`ToDo`
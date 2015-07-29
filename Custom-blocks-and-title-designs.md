When creating a project with Atavist, there are all sorts of things you can insert into your project: an image, a video, a Google map, an embedded SoundCloud audio player, and more. These are blocks. 

You also have an array of title treatments to choose from when assembling a project and the sections within it, ranging from the simple to the dramatic. These are title designs.

This guide describes how to make your own. 

### What is a block? 

A block is a bundle of stuff that lives within, and is supplementary to, the text content of an Atavist project. A block can be simple, like an image or a video, or complex, like an interactive chart. 

When developing blocks, you’ll be developing block types, which can be reused and separately configured within and across projects. A custom image block can be created once and used many times, with many different images, as can a custom quotation block with many different quotations. 

A block will exist in two environments: in the Atavist editor and in published Atavist projects. In both cases, under the hood, the block is the same: the same HTML, the same CSS, and the same JavaScript. Blocks don’t look and work exactly the same in these two environments, though. Any configurable properties of a block are adjustable in the editor environment but locked down in published projects. And because blocks inherit some styles from the environment around them — fonts, colors, sizing, and spacing — a given block will look different in the Atavist editor and in a published project. 

Blocks are web components, a cutting-edge web technology that allows for the creation of self-contained, reusable elements. Blocks use Google’s [Polymer library](https://www.polymer-project.org), which sits atop the web components spec and makes working with custom elements easy. Creating a custom block doesn’t require deep knowledge of Polymer, though — just some basics. 

### What is a title design?

It’s a layout, appearing at the top of a project or section, whose primary function is to display a title, subtitle, and byline. Title designs can be understated, including only bare essentials, or eye-catching,  consisting of images, graphic elements, and animations. 

Title designs are built in the same way blocks are, making use of nearly all the same fundamental concepts and components. To cut down on verbiage, this developer guide uses the term “blocks” exclusively, but “blocks and title designs” is almost always intended. Where meaningful distinctions exist, they will be identified. 

See [Developing title designs](#) for information specific to custom title design creation. 

# Getting started

To create a custom block, from the My Projects page, click “Develop.” Then, from the left sidebar, click “Block.” Then click “New Block.” (For a new title design, of course, select “Title Design” from the sidebar, and then “New Title Design.”) 

When you create a brand new block, you’ll see that we’ve included some sample code to get you started. In fact, it’s a working block. If you click “Save,” open up a new Atavist project, and insert the newly minted block into your project, you’ll see a custom block, containing a simple image element, staring back at you. (The starter title design includes project data — title, subtitle, and byline — as well as an image.) When developing a block of your own, you may find yourself using a similar workflow: making a change to your custom block, saving it, examining your custom block in the Atavist editor, and then previewing your test project to see the block in a reader-facing environment. 

A custom block has these constituent parts: 

* Markup (HTML) — defines what exists inside the block
* Custom element registration (JavaScript) — defines handler functions for certain moments in the block’s lifecycle, what properties of the block are editable by users (and what functions to execute when they _are_ edited), and Atavist environment-specific properties (e.g., what alignment options the block supports) 
* Styles (Sass) — defines a block’s styles
* Editable field definition (JSON) — defines the form elements used to configure the block in the Atavist editor
* Images and other assets — allows images, fonts, and other assets to be included within the block

Let’s take them one at a time. 

# Markup — HTML

The HTML field is straightforward. It contains markup for any elements you’d like to include inside your block. (It should not include markup for the top-level block element itself; we take care of that.) Anything that’s valid HTML is valid here. 

You can also include what we call _subcomponents_, convenience elements we’ve created to streamline the block development process. These include:

* `atavist-image` — A basic image subcomponent, which can behave either as an `<img>` tag or as a div with a `background-image` property, and which loads images responsively
* `atavist-caption` — A basic single paragraph subcomponent, which accepts a single paragraph of text and supports basic text editing capabilities (like bolded, italicized, and hyperlinked text). 
* `atavist-text` — A multiple-paragraph subcomponent, for long blocks of richly editable text. 
* `atavist-multibackground` — A subcomponent that allows for configurable background-appropriate fills, like images, looping videos, and solid colors. We use it extensively in our title designs.

For more information about subcomponents and how to use them, see [Subcomponents](#).

* You’ll likely be adding classes to the elements you define in your markup. We don’t prefix or otherwise sanitize these class names; they make it through cleanly. If, when testing your block, you find it’s not looking right, double-check the class names, and make sure your block isn’t accidentally inheriting styles defined in the Atavist editor or Atavist project template. In general, it’s a good idea to avoid generic class names.
* It might be desirable to add classes or other attributes to the top-level block element. You can’t do this in the HTML field. You can do it in JavaScript, though, like this: 
    
    `this.setAttribute('my-attribute', value);`
    
    See [Custom element registration](#) for more information. 

# Custom element registration — JavaScript

Blocks are web components. In order to create blocks as web components, Atavist uses Google’s [Polymer library](https://www.polymer-project.org), which requires that custom elements be defined a certain way via JavaScript. That happens here. This means that, though it sits alongside the HTML and Sass fields, the JavaScript field isn’t merely “the JavaScript field”: it’s where the custom element is registered, which is necessary for it to work. This field can’t be blank.

    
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

(If you’re interested in the Polymer library and would like a deeper understanding of custom element registration, it’s worth reading Polymer’s docs, particularly the sections on [registration and lifecycle](https://www.polymer-project.org/1.0/docs/devguide/registering-elements.html) and [declared properties](https://www.polymer-project.org/1.0/docs/devguide/properties.html).)

Let’s look at a basic example of custom element registration: 

	Polymer({
		properties: {
			text_color: String,
			value: '#ff0000',
			observer: 'text_colorChanged'
		},
		text_colorChanged: function(val) {
			this.querySelector('p').style.color = val;
		},
		created: function() {
			// `created` lifecycle callback
		},
		ready: function() {
			// 	`ready` lifecycle callback
		},
		attached: function() {
			// `attached` lifecycle callback
		}
	});

There are, essentially, two things going on here: 

1. Block initialization logic, as handled by the lifecycle callbacks `created`, `ready`, and `attached`
2. Declared property management, as handled by the `properties` object and any associated `observer` callbacks (`text_colorChanged`, in the above example)

## Block initialization

Before becoming fully functional, a block goes through a series of lifecycle events. It works like this: 

- The top-level block element is created in memory. The `created` callback is executed. 
- The block’s child nodes — its “local DOM” — are added to the top-level node. 
- The block’s `ready` callback is executed. If the block’s local DOM includes any Polymer elements, the block’s `ready` callback will wait for all child Polymer elements to execute _their_ `ready` callbacks before executing its own.
- The block is attached to the DOM tree and its `attached` callback is executed. (The `attached` callback is executed whenever the block is attached to the DOM. If a block is dynamically moved around the DOM, as happens in the Atavist editor when adjusting a block’s position in a project, `attached` will execute again when the block is inserted at its new position.)

Opportunities to perform block initialization logic exist at the `created`, `ready`, and `attached` stages. In general, `ready` is the most useful callback; it executes earlier than `attached`, and, unlike `created`, it allows you to access any of the block’s child elements. Depending on your block’s design, though, each can be useful. All lifecycle callbacks are optional. 

Atavist maintains client-side APIs your block can use. At present, there are two: the Library API and the In View API, both useful in block initialization logic. For more information, see [Atavist APIs](#).

## Declared properties

A block can declare one or more public _properties_, defined in the `properties` object as part of the block’s registration. Public properties essentially define a block’s API, indicating which aspects of the block exist to be edited by users. Properties can also come with _observers_, or functions that are executed whenever the property changes. If my `text_color` property changes from `red` to `green`, it’s the observer function that’s responsible for updating the block’s appearance. 

A map block’s properties object might look like this: 

	properties: {
		marker_color: {
			type: String,
			value: '#ff0000',
			observer: 'marker_colorChanged'
		},
		points: {
			type: Array,
			value: function() { return []; },
			observer: 'pointsChanged'
		}
	}

From this properties object, one can infer the block’s API: the user can add points to the map and can adjust the colors of the map markers. 

Individual properties require a `type`, and may also have a `value` and `observer`: 

- type (required): The property’s data type. Accepted values are Boolean, Date, Number, String, Array or Object
- value: The property’s default value. `value` can be a function that returns a value. In fact, to avoid issues of prototypal inheritance, if the value is meant to be an object or array unique to the block (as is the case with `points` in the above example), the `value` _should_ be a function that returns an object or array. 
- observer: The name of the method, expressed as a string, to be called when the value of the property changes. 

When a property changes and its observer method is called, the new and old value of the property are passed in as arguments: 

	text_colorChanged: function(newValue, oldValue) {
		this.querySelector('p').style.color = newValue;
		console.log('The old value was', oldValue);
	}

From within any of a block’s methods — lifecycle events handlers, property observer callbacks, and any other methods you define on the block’s prototype — you can access the value of a property with `this.property_name`. 

## Other properties

When creating a new custom element, you can define values for a handful of Atavist-specific properties. These are defined on the prototype object, alongside the `properties` object and lifecycle callbacks, like this: 

	Polymer({
		alignments: ['center', 'left', 'right'],
		properties: {
			marker_color: {
				type: String,
				value: '#ff0000',
				observer: 'marker_colorChanged'
			}
		},
		…
	});

- alignments (type: Array) — Pass in an array containing a list of alignment options the block supports. Accepted values are `left`, `right`, `center`, and `full`. If this property is not defined on your block, all alignment options will be supported by default. Does not apply to title designs.
- default_alignment (type: String) — Pass in a string naming the alignment option the block should default to when first inserted by a user into a project. Accepted values are `left`, `right`, `center`, and `full`. If this property is not defined on your block, `center` is used by default. Does not apply to title designs.
- draggableInEditor (Type: Boolean) — If `true`, when users reposition your block in the Atavist editor by dragging it, the actual block node and its contents will be used as the dragged object. If `false`, a lightweight placeholder element will be used. Certain complex blocks (e.g., those that include iframes) perform poorly when dragged; in such cases, `false` should be used. If this property is not defined on your block, its default value is `true`. Does not apply to title designs.
- is (Type: String) — If you’re familiar with Polymer, you know that specifying the `is` property, which gives a custom element’s its tag name, is usually critical. For blocks created within Atavist, though, it’s not, as Atavist will automatically create and manage a namespaced custom element tag name for your block, one you as block creator don’t need to know or worry about. If you do specify an `is` value, it will be added as a class to your block.

# Styles (Sass)
    
The Sass field determines your block’s styles. Style rules defined in this field are namespaced. If your block includes a paragraph element, for example, you can safely define a style rule like so, without fear of contaminating the Atavist editor or published project environments in which the block will exist: 

	p {
		color: #ff0000;
	}

This namespacing is achieved via Sass. When a CSS stylesheet for the block is compiled, the contents of the Sass field will be nested within a block-specific selector, like this: 

	.custom-element-12345 {

		/* contents of Sass field begin here */

		p {
			color: #ff000;
		}

		/* contents of Sass field end here */

	}

A few things to keep in mind when writing styles in the Sass field: 

- If you know CSS but aren’t familiar with Sass, don’t worry. Anything that’s valid CSS is valid Sass. 
- To reference the block element itself, use the `&` character, like this: 

    	& {
		    background-color: #f9f9f9;
		    border: 1px solid #333333;
	    }

- The `&` character can also stand in for the block element with complex selectors. For example, to define a block style specific to the Atavist editor environment, you can use the `.page-compose` class (which appears on the body element within the Atavist editor) and the `&` character, like this: 

    	.page-compose & {
		    background-color: #ffffff;
		    border: 1px solid #777777;
	    }

- The Sass field accepts all valid Sass, but because the contents of the Sass field, when compiled, are nested within another rule (one that uses a selector specific to the block type), `mixin` definitions and control directives (like `@if` and `@else`) aren’t allowed. Sass variables can safely be defined and used, though. 

# Editable field definition (JSON)

After inserting a block into a project in the Atavist editor, you can click its “Edit” button to reveal an editing sidebar. Here you’ll find fields you can manipulate to change the block. If it’s an image block, you’ll see an image uploader. If it’s a Giphy block, you’ll see a field where you can type in a search term. The fields you see are defined by the block via JSON. Each field corresponds one-to-one with a public property, defined in the block’s `properties` object (see Declared Properties in Custom element registration, above). When a user changes the value of a field — e.g., by uploading an image or by entering a new search term — the corresponding property on the block changes. (If an observer method is associated with the property, that method is called. This chain of events accounts for a user’s impression that edits made in the left sidebar are reflected instantly in the block.)

If your block has a `title_text` property (a string of text) and a `text_color` property (a color value), your fields definition JSON might look like this: 

	{
		"title_text": {
			"type": "text",
			"label": "Title Text",
			"placeholder": "Write a title..."
		},
		"text_color": {
			"type": "colorpicker",
			"label": "Text color",
			"default": "#ff0000"
		}
	}

The keys used here — `title_text` and `text_color` — match _exactly_ the respective property names of the block. Within each field definition, the `type` property defines what type of form element is displayed in the block editing sidebar and `label` property defines what helper label appears below the field. Beyond that, each field type supports its own properties. 

To learn what field types are supported and how to use them, see [Field types](). 

Most field types support a `default` property, which sets the field’s value if none is present. Because fields correspond with block properties, and because block properties set their own defaults, `default` isn’t of much use. As soon as a user clicks a block’s “Edit” button and the sidebar appears, the fields present will pull in values from the block’s various properties. If a user hasn’t touched a particular property, the block’s default, not the form element’s default, will take effect. 

## Field definition validation

The field definition JSON must be valid. To check if yours is, click the “Is Your JSON valid?” button. To see a preview of what your fields will look like, click the “Preview Fields” button, and a modal with fields as you’ve defined them will appear. 

# Images and other assets

It’s possible to include images and other assets in your block by uploading them in the “Images” or “Other assets” areas of the block editor. These assets, unlike any user-uploaded assets associated with something like the `atavist-image` subcomponent, will be the same for each instantiation of the block. You can then reference paths to the assets from within the HTML or Sass fields. 

When uploading an asset, specify a unique key. Then, in your HTML or Sass, use `{{= =}}` tags to reference the path to the asset. If your unique key is `logo_svg`, you’d reference its path like this: `{{= logo_svg =}}`. 

When referencing an uploaded image file, you can reference the raw asset in the same way — `{{= my_image =}}` — _or_ you could use Atavist’s image-processing service to generate a cropped or scaled asset. An image cropped to 500 x 500 pixels, for example, would look like this: 

    {{= mykey_crop~500x500 =}}

Cropped and scaled images can be produced only from assets uploaded to the “Images” area. To learn more about cropping and scaling assets, see [Images Derivatives](http://help.atavist.com/adk:image-derivatives). 

# Developing title designs

Title design development employs nearly all the same concepts as block development, from the way markup is written, custom element registration is handled, and fields are defined. Title design development differs from the development of blocks, though, in two important ways: 

1. **Project and section data binding**. Title designs can use the `atavist-story-data` subcomponent to bind text that appears on title designs to project data: a project’s title, subtitle, byline, or description. Likewise, images can use the `data_key='title_page'` attribute to indicate an image is to be used to represent a project in certain contexts, like the My Projects page. To learn more, see [atavist-story-data](#) and [Binding to project and section data with `data_key`](#). 
2. **Defining certain styles**. A title design appears within two environments: in a published reader project, and in the title designer previewer within the Atavist editor. Some additional work must be done to make title designs take stylistic cues from a user’s chosen theme, as well as to ensure a title design looks right when previewed in the Atavist editor. See [Defining title design styles](#) below. 

## Defining title design styles

There are two things to keep in mind when defining styles for a title design. First, certain accommodations need to be made for the title design to be rendered correctly in the title design previewer within the Atavist editor. Second, any title design styles that should be inherited from or defined by a user’s chosen theme should be implemented not with hardcoded Sass style rules, but with helper classes set on elements in the title design’s markup. 

### Supporting the title design previewer

The Atavist editor’s title design previewer, which renders a scaled-down but accurate depiction of a user’s chosen title design, isn’t an iframe as you might expect. It’s a regular `<div>`, drawn at roughly the size of a viewport, and shrunk down with `transform: scale()`. That means viewport-specific style rules won’t be properly applied. This has a few common implications: 

- `vh` and `vw` units won’t be rendered correctly. Because the title design will be slotted into a `<div>` with a defined height value, percentage units work: `height: 100%` instead of `height: 100vh`. 
- Viewport-based media queries aren’t applied properly. To get around that, a `.small-breakpoint` class is appended to the Atavist editor `body` element when a user previews a title design using the “Mobile” size. 

### Title design helper classes

Title designs are meant to work across user-defined themes, inheriting typographical styles, colors, spacing, and alignment values from the projects in which they’re deployed. That means, in certain cases, that style properties shouldn’t be hardcoded as a style rule defined in a title design’s Sass. A `font-family` specified there, for example, might clash with the type styles of a project’s theme. 

Instead, a helper class can be applied to the appropriate element. Helper classes exist for a variety of styles: text color, background color, heading sizes, text column width and alignment, and more. 

To use a helper class, apply it within your title design’s markup. Making an `h1` element’s color match the color of body text within a project, for example, might look like this: 

	<h1 class="atavist-cover-text-color">
		<atavist-story-data key="the_title" data_key="title" placeholder="Write a title…"></atavist-story-data>
	</h1>

For a full list of available helper classes, see [Title design helper classes reference]().

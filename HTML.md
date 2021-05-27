### Introduction:
* hyper text markup language used to build websites

  ` <!DOCTYPE html>`

    `<html>`

    `<head>`

    `<title>Page Title</title>`

    `</head>`

    `<body>`

    `<h1>This is a Heading</h1>`

    `<p>This is a paragraph.</p>`

    `</body>`

    `</html>`

* The `<!DOCTYPE html>` declaration defines that this document is an HTML5 document
* The `<html>` element is the root element of an HTML page
* The `<head>` element contains meta information about the HTML page
* The `<title>` element specifies a title for the HTML page (which is shown in the browser's title bar or in the page's tab)
* The `<body>` element defines the document's body, and is a container for all the visible contents, such as headings, paragraphs, images, hyperlinks, tables, lists, etc.
* The `<h1>` element defines a large heading
* The `<p>` element defines a paragraph
* some HTML elements have no content (like the `<br>` element). These elements are called empty elements. Empty elements do not have an end tag!
* HTML tags are not case sensitive: `<P>` means the same as `<p>`

***

### HTML Attributes:
* All HTML elements can have attributes
* Attributes provide additional information about elements
* Attributes are always specified in the start tag
* Attributes usually come in name/value pairs like: name="value"
* **href Attribute** : The `<a>` tag defines a hyperlink. The href attribute specifies the URL of the page the link goes to
* **src Attribute** : The `<img>` tag is used to embed an image in an HTML page. The src attribute specifies the path to the image to be displayed and width and height attributes, which specifies the width and height of the image (in pixels) and alt attribute for the `<img>` tag specifies an alternate text for an image
* **style Attribute** : The style attribute is used to add styles to an element, such as color, font, size, and more.
* **lang Attribute**: `lang `attribute inside the `<html>` tag, to declare the language of the Web page. This is meant to assist search engines and browsers.
* **title Attribute**: The title attribute defines some extra information about an element. The title attribute defines some extra information about an element.

***
### HTML Headings
* HTML headings are titles or subtitles that you want to display on a webpage.
* HTML headings are defined with the `<h1>` to `<h6>` tags.
* `<h1>` defines the most important heading. `<h6>` defines the least important heading.
* Browsers automatically add some white space (a margin) before and after a heading.
* Use HTML headings for headings only. Don't use headings to make text BIG or bold.

***
### HTML Paragraphs
* A paragraph always starts on a new line, and is usually a block of text.
* A paragraph always starts on a new line, and browsers automatically add some white space (a margin) before and after a paragraph.
* `<p>`	Defines a paragraph
* `<hr>` Defines a thematic change in the content
* `<br>` Inserts a single line break
* `<pre>` Defines pre-formatted text

***
### HTML Styles
* Use the style attribute for styling HTML elements
* Use background-color for background color
* Use color for text colors
* Use font-family for text fonts
* Use font-size for text sizes
* Use text-align for text alignment

***
### HTML Text Formatting
* `<b>` - Bold text
* `<strong>` - Important text
* `<i>` - Italic text
* `<em>` - Emphasized text
* `<mark>` - Marked text
* `<small>` - Smaller text
* `<del>` - Deleted text
* `<ins>` - Inserted text
* `<sub>` - Subscript text
* `<sup>` - Superscript text

***
### HTML Quotation and Citation Elements
* `<abbr>`	Defines an abbreviation or acronym

> `<p>The <abbr title="World Health Organization">WHO</abbr> was founded in 1948.</p>`
* `<address>`	Defines contact information for the author/owner of a document

> `<address>`
> `Written by John Doe.<br>`
> `Visit us at:<br>`
> `Example.com<br>`
> `Box 564, Disneyland<br>`
> `USA`
> `</address>`
* `<bdo>`       Defines the text direction

> `<bdo dir="rtl">This text will be written from right to left</bdo>`
* `<blockquote>`Defines a section that is quoted from another source

> `<blockquote cite="http://www.worldwildlife.org/who/index.html">`
> `For 50 years, WWF has been protecting the future of nature.`
> `The world's leading conservation organization,`
> `WWF works in 100 countries and is supported by`
> `1.2 million members in the United States and`
> `close to 5 million globally.`
> `</blockquote>`
* `<cite>`	Defines the title of a work

> `<p><cite>The Scream</cite> by Edvard Munch. Painted in 1893.</p>`
* `<q>`	        Defines a short inline quotation

> `<p>WWF's goal is to: <q>Build a future where people live in harmony with nature.</q></p>`

***
### HTML Comments
* HTML comments are not displayed in the browser, but they can help document your HTML source code.
`<!-- Write your comments here -->`

***
### HTML Colors
* HTML colors are specified with predefined color names, or with RGB, HEX, HSL, RGBA, or HSLA values.
* An RGB color value represents RED, GREEN, and BLUE light sources.
* An RGBA color value is an extension of RGB with an Alpha channel (opacity).
* A hexadecimal color is specified with: #RRGGBB, where the RR (red), GG (green) and BB (blue) hexadecimal integers specify the components of the color.
* HSL stands for hue, saturation, and lightness.
* HSLA color values are an extension of HSL with an Alpha channel (opacity).

***
### HTML Styles - CSS
* CSS stands for Cascading Style Sheets.
* Inline - by using the style attribute inside HTML elements
* Internal - by using a style element in the <head> section
* External - by using a link element to link to an external CSS file

***
### HTML Links
* HTML links are hyperlinks.
* You can click on a link and jump to another document.
* An unvisited link is underlined and blue
* A visited link is underlined and purple
* An active link is underlined and red
* The target attribute specifies where to open the linked document.
* The target attribute can have one of the following values:
   1. _self - Default. Opens the document in the same window/tab as it was clicked_
   1. _blank - Opens the document in a new window or tab_
   1. _parent - Opens the document in the parent frame_
   1. _top - Opens the document in the full body of the window_
* Use the `<img>` element (inside `<a>`) to use an image as a link
* Use the mailto: scheme inside the href attribute to create a link that opens the user's email program
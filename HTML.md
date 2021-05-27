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

***
### HTML Images
* Use the HTML `<img>` element to define an image
* Use the HTML src attribute to define the URL of the image
* Use the HTML alt attribute to define an alternate text for an image, if it cannot be displayed
* Use the HTML width and height attributes or the CSS width and height properties to define the size of the image
* Use the CSS float property to let the image float to the left or to the right
* Use the HTML <map> element to define an image map
* Use the HTML <area> element to define the clickable areas in the image map
* Use the HTML usemap attribute of the <img> element to point to an image map

> `<img src="workplace.jpg" alt="Workplace" usemap="#workmap">`

> `<map name="workmap">`

>   `<area shape="rect" coords="34,44,270,350" alt="Computer" href="computer.htm">`

>   `<area shape="rect" coords="290,172,333,250" alt="Phone" href="phone.htm">`

>   `<area shape="circle" coords="337,300,44" alt="Coffee" href="coffee.htm">`

> `</map>`
* The HTML `<picture>` element allows you to display different pictures for different devices or screen sizes.

> `<picture>`

>   `<source media="(min-width: 650px)" srcset="img_food.jpg">`

>   `<source media="(min-width: 465px)" srcset="img_car.jpg">`

>   `<img src="img_girl.jpg">`

> `</picture>`

***
### HTML Tables
* Use the HTML `<table>` element to define a table
* Use the HTML `<tr>` element to define a table row
* Use the HTML `<td>` element to define a table data
* Use the HTML `<th>` element to define a table heading
* Use the HTML `<caption>` element to define a table caption
* Use the CSS border property to define a border
* Use the CSS border-collapse property to collapse cell borders
* Use the CSS padding property to add padding to cells
* Use the CSS text-align property to align cell text
* Use the CSS border-spacing property to set the spacing between cells
* Use the `colspan `attribute to make a cell span many columns
* Use the `rowspan `attribute to make a cell span many rows
* Use the id attribute to uniquely define one table

***
### HTML Lists
> * `<ul>`	Defines an unordered list
> * `<ol>`	Defines an ordered list
> * `<li>`	Defines a list item
> * `<dl>`	Defines a description list
> * `<dt>`	Defines a term in a description list
> * `<dd>`	Describes the term in a description list
* Use the HTML <ul> element to define an unordered list
* Use the CSS list-style-type property to define the list item marker
     *  _disc	Sets the list item marker to a bullet (default)_
     *  _circle	Sets the list item marker to a circle_
     *  _square	Sets the list item marker to a square_
     *  _none	The list items will not be marked_
* Use the HTML <li> element to define a list item
* Lists can be nested
* List items can contain other HTML elements
* Use the CSS property float:left to display a list horizontally
* The type attribute of the `<ol>` tag, defines the type of the list item marker
    1. type="1"	The list items will be numbered with numbers (default)
    1. type="A"	The list items will be numbered with uppercase letters
    1. type="a"	The list items will be numbered with lowercase letters
    1. type="I"	The list items will be numbered with uppercase roman numbers
    1. type="i"	The list items will be numbered with lowercase roman numbers

***
### HTML Block and Inline Elements
* There are two display values: block and inline
* A block-level element always starts on a new line and takes up the full width available
* An inline element does not start on a new line and it only takes up as much width as necessary
* The `<div>` element is a block-level and is often used as a container for other HTML elements
* The `<span>` element is an inline container used to mark up a part of a text, or a part of a document
* inline ele: `<a><abbr><acronym><b><bdo><big><br><button><cite><code><dfn><em><i><img><input><kbd><label><map><object><output><q><samp><script><select><small><span><strong><sub><sup><textarea><time><tt><var>`
*Block ele: `<address><article><aside><blockquote><canvas><dd><div><dl><dt><fieldset><figcaption><figure><footer><form><h1>-<h6><header><hr><li><main><nav><noscript><ol><p><pre><section><table><tfoot><ul><video>`

***
### HTML class Attribute
* The HTML class attribute specifies one or more class names for an element
* Classes are used by CSS and JavaScript to select and access specific elements
* The class attribute can be used on any HTML element
* The class name is case sensitive
* Different HTML elements can point to the same class name
* JavaScript can access elements with a specific class name with the `getElementsByClassName() `method

***
### HTML id Attribute
* The id attribute is used to specify a unique id for an HTML element
* The value of the id attribute must be unique within the HTML document
* The id attribute is used by CSS and JavaScript to style/select a specific element
* The value of the id attribute is case sensitive
* The id attribute is also used to create HTML bookmarks
* JavaScript can access an element with a specific id with the `getElementById()` method

***
### HTML Iframes
* The HTML `<iframe>` tag specifies an inline frame
* The src attribute defines the URL of the page to embed
* Always include a title attribute (for screen readers)
* The height and width attributes specifies the size of the iframe
* Use border:none; to remove the border around the iframe

***
### HTML - The Head Element
* The `<head>` element is a container for metadata (data about data)
* The `<head>` element is placed between the <html> tag and the <body> tag
* The `<title>` element is required and it defines the title of the document
* The `<style>` element is used to define style information for a single document
* The `<link>` tag is most often used to link to external style sheets
* The `<meta>` element is typically used to specify the character set, page description, keywords, author of the document, and viewport settings
* The `<script>` element is used to define client-side JavaScripts
* The `<base>` element specifies the base URL and/or target for all relative URLs in a page
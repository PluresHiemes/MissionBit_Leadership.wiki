# CSS

CSS stands for Cascading Style Sheet. 

##What CSS is for

 You may have noticed that your HTML page is pretty bland. There aren't any colors and every Element seems to go under the previous one. This is because HTMl is the **Structural** form of a website. CSS, on the other hand, is part of the **presentation** of website. In other words, is layered on top of HTML to modify the way it looks. If you want to change the color of text, modify somethings position, add a background image, or add a border around an item. CSS is what you will need.
CSS add style to a webpage.

## How to create a CSS file. 

To create a CSS file. just create a new file in brackets by going up to the **File** menu option and clicking on **new file**.

on mac you can also use the shortcut **command + n**

makes sure you save it as a .css file.


##CSS Syntax and Terminology   

![CSS syntax](http://www.w3schools.com/css/selector.gif)

The **selector** points to the HTML element you want to style.
That means that if you want to change all the color of the text found within the h1 tags, in CSS you would write this:

`h1{ 
    color: blue;}`


The **Property**, the second part of a CSS rule is a { block } with zero or more properties. Each property controls some presentation aspect of that element and its children, such as font-family or color.

In the example above. h1 is the Selector ( The HTML tag you want to modify) and the Color is the property( what aspect of the selector you want to change). blue is the value you are giving to the color property. Keep in mind that you can do much more than just change the color of a tag. Also all other changes that you want to make to the selector must be done within the same code block. That is, if you wanted to change the position of text, the backround-color, and add a border to the h1 then you would make add a few lines to the code above. It would in turn look like:

    h1{ color: blue;

        left: 50px; 

        border: border: 5px solid red;

        background-color: green;}`

## Linking to HTML.

To link the a css page to HTML. write 
    <link rel= "stylesheet" type= "text/css" href= "~filename~.css"> 

note that ~filename is the name YOU have assigned to your file.

## Moving things.

If you want to change the position of things inside your page, you will need to use the **position** property in CSS.



for example if you want to change the positions of an img:

    img{
         position: relative;
         top; 100px;
         right: 100px;
    }
     
This code will move and image  up by 100px and right by 100px.

The Position property has 4 settings: Static, Relative, Absolute, and Fixed.

**Static:** This is the default for every single page element. This means that elements will float as they normally would. 


**Relative:** behaves the same as static unless you add some extra properties.Setting the **top, right, bottom, and left** properties of a relatively-positioned element will cause it to be adjusted away from its normal position. Other content will not be adjusted to fit into any gap left by the element.

**Fixed**: element is positioned relative to the viewport (the screen itself), which means it always stays in the same place even if the page is scrolled. As with relative, the **top, right, bottom, and left** properties are used.


**Absolute**: the trickiest position value. absolute behaves like fixed except relative to the nearest positioned ancestor instead of relative to the viewport. If an absolutely-positioned element has no positioned ancestors, it uses the document body, and still moves along with page scrolling.

 
## More examples

### Changing background color

If you wanted you wanted to change the background color of the entire webpage, you modify the <body> tag by writing:

` body{ background-color: blue;}`

## Changing background-image

If you want to add a background image to the entire website, you write;

`body{ background-image:url('The link to the image');}`


## Resources
For a much more extensive guide and list of things you can do with CSS check out 

[W3schools CSS page](http://www.w3schools.com/css/default.asp)


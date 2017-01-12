#CSS Basics
##Block vs. Inline:
[MDN on block vs inline](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements)
###Formatting
By default, block-level elements begin on new lines, but inline elements can start anywhere in a line.
###Content model
Generally, block-level elements may contain inline elements and other block-level elements. Inherent in this structural distinction is the idea that block elements create "larger" structures than inline elements.
1. [List of inline elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements)

##Floats:
Floats are used to bring block-content
```css
.float-left {
  float: left;
  margin-right: 10px;   
}
.float-right {
  float: right;
  margin-left: 10px;   
}
```


#CSS Basics
##Block vs. Inline:
[MDN on block vs inline](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements)
###Formatting
By default, block-level elements begin on new lines, but inline elements can start anywhere in a line.
###Content model
Generally, block-level elements may contain inline elements and other block-level elements. Inherent in this structural distinction is the idea that block elements create "larger" structures than inline elements. 
- Some block containers may be set to fill the full width of the page and others will be set to specific widths.
- If no width is set, it naturally expands to fill its parent container. 
- If no height is set, it will naturally fit any elements within it—assuming they are not floated or positioned.
- Will be placed below existing elements—assuming they are not floated or positioned.
- Margins and/or padding can be applied. 
- Ignores the vertical-align property. 

1. [List of inline elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements)

##Floats:
Floats are used to bring block-content in horizontal alignment, as opposed to one element following another, as block-content naturally has line breaks after each line.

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


#CSS Basics
##Block vs. Inline:
[MDN on block vs inline](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements)
###Formatting
By default, block-level elements begin on new lines, but inline elements can start anywhere in a line.
###Content model
Generally, block-level elements may contain inline elements and other block-level elements. Inherent in this structural distinction is the idea that block elements create "larger" structures than inline elements. 
[List of block elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements)
For block-level elements:
- Some block containers may be set to fill the full width of the page and others will be set to specific widths.
- If no width is set, it naturally expands to fill its parent container. 
- If no height is set, it will naturally fit any elements within it—assuming they are not floated or positioned.
- Will be placed below existing elements—assuming they are not floated or positioned.
- Margins and/or padding can be applied. 
- Ignores the vertical-align property. 


[List of inline elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements)
A common inline element is the span. When a span is set around any elements, <span>it creates a box around that content like this, which in this case has a a background color set to it <span> without breaking the flow of the content like the block does.
For inline elements:
- Flows along with the text content
- Will not clear previous content to drop to the next line like block elements
- Will ignore top and bottom margin settings, but will apply left and right margins, and any padding will ignore the width and height properties
If floated left or right, will automatically become a block-level element, subject to all block characteristics
Is subject to the vertical-align property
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
##ClearFix hack to bring blocks coming after horizontally aligned blocks, where the last block may be short, to be properly set on the left and below the first horizontally aligned block.
```css
.clearfix:after {
  content: " ";
  display: table;
  clear: both;
}
```


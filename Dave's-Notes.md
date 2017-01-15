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
##Horizontal centering with margin: auto
When you wish to center a container within its parent container:
1. Centered containers will only work on block elements.
2. The centered container must have an assigned width smaller than its parent container. This will prevent the new centered contained from stretching the full width and filling the parent container.
3. Then the margin can be set to auto which will horizontally center that container by splitting the space on the left and right sides of the container evenly between the two margins.
##Vertical centering
Text, images, and containers can be vertically aligned within any container by writing this code:
'''css
.element {   
  position: relative;   
  top: 50%;   
  transform: translateY(-50%); 
}
'''
You may need proper vendor prefixes, like -ms-transform and -webkit-transform to make sure it works everywhere. 
Also Since the 50% transform has a chance of placing an object on a "half pixel", this can cause the content to appear blurry. The solution is to set the parent element to preserve-3d which will fix this issue:
'''css
HTML  CSS  JS  Result
Edit on 
/* Vertically Alignment Code */
.text-box p {
  position: relative;
  top: 50%;
  -webkit-transform: translateY(-50%);
  -ms-transform: translateY(-50%);
  transform: translateY(-50%);
}

.image-box img {
  position: relative;
  top: 50%;
  -webkit-transform: translateY(-50%);
  -ms-transform: translateY(-50%);
  transform: translateY(-50%);
}

.text-block-box p {
  position: relative;
  top: 50%;
  -webkit-transform: translateY(-50%);
  -ms-transform: translateY(-50%);
  transform: translateY(-50%);
}
'''
##Box model
There are 2 ways to apply the box model
```
box-sizing:content-box; /* Default setting - the original and normally the current way, default for CodePen */
box-sizing:border-box;  /* Newer setting introduced in CSS3 */
```
###Content-box
Most designers prefer to use the CSS3 border-box sizing method, without understanding this content-box theory, your projects could run into trouble when you overlook the box-sizing setting.
When calculating width, content-box

```
Total element width = 
  container width
+ left padding
+ right padding
+ left border
+ right border
+ left margin
```
So for an element that measures 620:
```css
box-sizing: content-box; /* Default setting */
width: 510px;
margin: 0 25px;
padding: 0 25px;
border: 5px solid #000;
```

###Border-box
Widths will be deducted from the element automagically when including borders, margins and padding:
```css
box-sizing: border-box; 
width: 620px;
margin: 0 25px;
padding: 0 25px;
border: 5px solid #000;
```


If you want to use this border-box within your own projects and update all the block elements as well, you can use this code:
```css
*, 
*:before, 
*:after {           
   box-sizing: border-box; 
}
```
The use of the * is the universal way to select every HTML element. The :before and :after are new with CSS3 and they are called pseudo elements.

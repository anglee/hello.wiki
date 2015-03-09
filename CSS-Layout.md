## Source
My notes of reading http://learnlayout.com/

## The `display` property
- different element types have different default display value
- The most common is `block` or `inline`

### block
- e.g. `div`, `p`

### inline
- e.g. `span`

### none
- `display: none;` renders the page as if the element does not exist
- `visibility: hidden;` hides the element, but the element still take up space

## Setting the `width`
Setting the `width` of a block-level element will prevent it from stretching out to the edges of its container. If the browser window is narrower than the width of your element, the browser creates a horizontal scrollbar.

## `margin: auto;`
To horizontally center the element within its container, set the left and right margins to "auto" i.e. `margin: 0 auto;`

margin [Syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)
```
margin: style                  /* One-value syntax   */  E.g. margin: 1em; 
margin: vertical horizontal    /* Two-value syntax   */  E.g. margin: 5% auto; 
margin: top horizontal bottom  /* Three-value syntax */  E.g. margin: 1em auto 2em; 
margin: top right bottom left  /* Four-value syntax  */  E.g. margin: 2px 1em 0 auto; 

margin: inherit
```

## using `max-width`
Improve the browser's handling of small windows.

## `border-box`
When `box-sizing` is set to `border-box` will make padding and border no longer increase the width.
```
* {
  -webkit-box-sizing: border-box;
     -moz-box-sizing: border-box;
          box-sizing: border-box;
}
```

## position
'positioned' elements is an element whose position is not `static`(the default), e.g. position: absolute, relative, fixed

**static**
* the default
* static to the flow
* Not ‘positioned’, meaning cannot be used as a parent frame for absolute

**absolute**
* absolute x, y in the ‘closest’ ‘positioned’ frame
* If an absolutely-positioned element has no positioned ancestors, it uses the document body

**relative**
* exactly like static (unless you add some extra properties), the only difference is, it is considered ‘positioned'

**fixed**
* always relative to the browser window (the viewport)

position [example](http://learnlayout.com/position-example.html)

## float
Float is for wrapping text around images
```
img {
  float: right;
  margin: 0 0 1em 1em;
}
```

* use `clear` to clear the elements that follows the floating element. clear left/right/both

When the image (floating) is taller than the container div, it will [overflow outside of its container](http://learnlayout.com/clearfix.html). To fix it (called the clearfix hack) add
```
.clearfix {
  overflow: auto;
}
```
more about clearfix: http://stackoverflow.com/questions/211383/which-method-of-clearfix-is-best

float layout [example](http://learnlayout.com/float-layout.html)


## media query
example
```
@media screen and (min-width:600px) {
  nav {
    float: left;
    width: 25%;
  }
  section {
    margin-left: 25%;
  }
}
@media screen and (max-width:599px) {
  nav li {
    display: inline;
  }
}
```
---
Other notes
* Padding on the **in** side of the border
* margin on the **out** side of the border

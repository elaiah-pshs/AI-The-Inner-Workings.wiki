Listed below are all the attributes, properties, and other things I used in this project.

### 1. CSS `:focus` Pseudo-class
```css
:focus {
    outline: 0.25rem solid #A3E3F3;
    outline-offset: 0.125rem;
}
```
The CSS `:focus` pseudo-class styles an element depending on whether it is focused or not. You can focus an element by pressing the tab key. Elements are focused from the top of an HTML document to the bottom. Also, by default, only links and input fields (of any form) are focused.

<br>

### 2. CSS `:focus-within` Pseudo-class
```css
#navbar:focus-within #navbar-icon img {
    transform: rotate(-180deg);
    transition: var(--transition-speed);
}

```
The CSS `:focus-within` pseudo-class functions like the `:focus` pseudo-class, except it also triggers when a child of the element being styled is focused.

<br>

### 3. HTML `tabindex` Attribute
```html
<section class="content" id="section-1" tabindex="0">
</section>
```
The HTML `tabindex` attribute allows an element to be focused using the tab key even if this element is not a link or an input field.

* A value of 0 means that the element will follow the default elenment focusing order.
* A value greater than 0 means that the element will be highlighted before everything else.
* A value greater than 0 means that the element will be highlighted after everything else.
* If an element has a greater `tabindex` than another element, it will be highlighted first.
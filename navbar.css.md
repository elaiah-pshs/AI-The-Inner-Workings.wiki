Listed below are all the CSS rules, properties, values, and other things I used in `navbar.css`. Please make sure to read all the previous pages first, as I may have also used some tricks from those pages in `navbar.css`.

### 1. CSS Minimum and Maximum Properties
```css
.nav-link img {
    width: 2rem;
    min-width: 2rem;
    margin: 0 1.5rem;
}
```
There are CSS properties out there that allow you to set the minimum and maximum values of certain properties. In the example above, the style sets the minimum wisth of the navigation bar icons to `2rem`, or, in the case of this website, `48px`. Then again, there is a lot more to these properties. I would recommend [this](https://ishadeed.com/article/min-max-css/) article by Ahmad Shadeed.

<br>

### 2. CSS `text-transform` Property
```css
.logo {
    text-transform: uppercase;
}
```
The CSS `text-transform` property simply states the casing of the text it styles, whcih can be uppercase (all letters are capital), lowercase (all letters are small), capitalize (only first letters are capital), or none (default).

<br>

### 3. CSS `letter-spacing` Property
```css
.logo {
    /* Puts a space in between each character that is 0.3 times the width of the
    character "0" */
    letter-spacing: 0.3ch;
}
```
The CSS `letter spacing` property modifies the space between each character in the text it is styling. In the example above, there will be a space of `0.3ch`, or 0.3 times the width of a "0" character, between each character.
 
<br>

### 4. CSS `+` Selector
```css
.navbar:hover + div {
    width: 100vw;
}
```
The CSS `+` selector points to the element right after a certain element. In the example above, the rule is targeting a div right after an element with a class of `.navbar` that is being hovered on.
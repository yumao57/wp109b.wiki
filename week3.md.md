# CSS Selectors
CSS selectors are used to "find" (or select) the HTML elements you want to style.

We can divide CSS selectors into five categories:

* Simple selectors (select elements based on name, id, class)
* Combinator selectors (select elements based on a specific relationship between them)
* Pseudo-class selectors (select elements based on a certain state)
* Pseudo-elements selectors (select and style a part of an element)
* Attribute selectors (select elements based on an attribute or attribute value)
# [All CSS Simple Selectors](https://www.w3schools.com/css/css_selectors.asp)
Selector      | Example    | Example description
:------------:|:----------:|:------------------:
#id           | #firstname | Selects the element with id="firstname" 
.class        | .intro     | Selects all elements with class="intro" 
element.class | p.intro    | Selects only <p> elements with class="intro" 
\*            | *          | Selects all elements 
element       | p          | Selects all \<p> elements 
element,element,.. | div, p | Selects all \<div> elements and all \<p> elements 

# [All CSS Combinator Selectors](https://www.w3schools.com/css/css_combinators.asp)
Selector          | Example | Example description
:----------------:|:-------:|:------------------:
element element	  | div p   | Selects all \<p> elements inside \<div> elements 
element>element   | div > p | Selects all \<p> elements where the parent is a \<div> element 
element+element   | div + p | Selects the first \<p> element that are placed immediately after \<div> elements 
element1~element2 | p ~ ul  | Selects every \<ul> element that are preceded by a \<p> element 




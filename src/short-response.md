# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**

- The `<head>` section contains meta data about the website that will *not* show on the webpage.
- The `<body>` section contains all the elements that *will* show up on the webpage.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**

- Semantic elements describe the element's intended use. By using `<div>`, it makes each section's usage unclear rather than using `<main>` or `<header>`.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
ul {
  background-color: yellow;
}
.vegetable {
color: green;
}
#fruit {
  font-weight: bold;
}
```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**

- The content area describes the actual content, like an image or text.
- The padding area describes the space between the border and the content boxes.
- The border area describes the line around the padding. 
- The margin area describes the space between elements.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**

- By using `box-sizing: border-box`, elements that include padding and border will have these added towards the width and height. Otherwise, elements will be shown with different sizes.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**

- `display: block` is applied to most elements, and displays elements in a block and can have their width and height set.
- `display: inline` is for elements such as `<a>` and displays elements horizonally within a line of text. They cannot have their width and height changed.
- `display: inline-block` is on no elements by default but can be set.
- You might use `inline-block` if you want elements to be displayed horizontally but have their width and height be able to be modified. 


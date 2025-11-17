# Getting Started with DOM Manipulation in JavaScript

![Laptop with code](https://images.unsplash.com/photo-1550063873-ab792950096b?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

The DOM, or Document Object Model, is a tree-like representation of the entire HTML document on the page. The DOM is created by the browser after loading the html file, allowing us to communicate with the various elements that appear on the screen.

We can access any element in the DOM and modify it using JavaScript. In this brief tutorial we will cover how to select elements, change their text, and react to user actions.

## 1. Selecting an element

To do anything with the DOM, you first need to select an element.

```javascript
const titleEl = document.querySelector("h1");
```

- **document** : Represents the whole web page.
- **querySelector("h1")** : Finds the first `<h1>` element on the page.
- **titleEl** : A variable that now points to that element in the DOM.

> Tip: `querySelector()` accepts any css selector, like `.class-name` or `#my-id`.

## 2. Reading and changing text

Once you have a reference to an element, you can read or update its text using properties like `innerText`.

```javascript
// Read the current text
console.log(titleEl.innerText);

// Change the text shown on the page
titleEl.innerText = "DOM Manipulation Basics";
```

Another common property is textContent, which returns all the text inside the element, including hidden parts and without layout formatting.

```javascript
console.log(titleEl.textContent);
```

> Rule of thumb:
>
> - Use innerText when you care about what is actually rendered.
> - Use textContent when you want the raw text, regardless of styles or visibility.

## 3. Responding to user actions

DOM manipulation becomes powerful when you combine it with events like button clicks.
Imagine this example:

```javascript
const headingEl = document.querySelector("#heading");
const buttonEl = document.querySelector("#change-btn");

buttonEl.addEventListener("click", () => {
  headingEl.innerText = "The DOM has been updated!";
});
```

- **addEventListener("click", …)** : Runs the provided function every time the button is clicked.
- Inside the function, we change `innerText`, so the user immediately sees new content.

> Tip: Events plus DOM manipulation = interactive pages. You can show/hide sections, update scores in a game, or display error messages in a form.

## 4. Putting it all together

**_Example:_**

```javascript
const messageEl = document.querySelector("#message");
const updateBtnEl = document.querySelector("#update-btn");

updateBtnEl.addEventListener("click", () => {
  messageEl.innerText = "Nice! You just manipulated the DOM.";
});
```

When the button is pressed:

1. The `click` event fires.
2. Our event listener runs.
3. `innerText` updates the paragraph, and the browser re-renders the new text.

For more details, check out the MDN docs on the [Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) and [HTMLElement.innerText](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText).

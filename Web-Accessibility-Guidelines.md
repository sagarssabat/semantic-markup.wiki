# About Web Accessibility

The Web must be accessible to everyone to provide equal access and equal opportunity to people with disabilities. An accessible Web can help people with disabilities participate more actively in society.

## Making Web Accessible

Making the web accessible depends on the developer's building for the web.
Web accessibility depends on several components working together, including web technologies, web browsers and other "user agents", authoring tools, and websites.

## Key points to consider making your Web page Accessible

1. Use headings correctly to organize the structure of your content

1. Include proper alt text for images

1. Give your links unique and descriptive names

1. Use color with care

1. Design your forms for accessibility

1. Use tables for tabular data, not for layout

1. Ensure that all content can be accessed with the keyboard alone in a logical way

1. Use ARIA roles and landmarks (but only when necessary)

1. Make dynamic content accessible

### Points to consider while creating a Markup

1. Strict DOCTYPE

1. Character Set & Encoding Characters

1. All contents should be defined in HTML elements. Also, it is equally important that the elements used are defined by [W3C](https://www.w3.org/standards/) standards.

1. `img` element should not miss `alt` attribute with proper description.

    > Random text won't work here as people with disabilities won't come to know about the image that is placed. Example:

    ```html
    <img src="rex.jpg" alt="a picture of Rex, the cat" />
    ```

1. `input` element, `type` of "text", missing an associated label.

    > - Add a `label` element that surrounds the control's label.
    > - Set the `for` attribute on the label element to the same value as the id attribute of the control.
    > - And/or add a `title` attribute to the `input` element.
    > - And/or create a `label` element that `contains` the input element.
    > - Example:

    ```html
    <label for="firstname">First name:</label>
    <input type="text" name="firstname" id="firstname" tabindex="1" />
    ```

1. Add text to the `label` element.

    > Add text to the a element or the title attribute of the a element or, if an image is used within the anchor, add Alt text to the image.
    > Example: `<label for="name">First name: </label>`

1. Anchor tag contains no text

    > Add text to the a element or the `title` `attribute` of the a element or, if an image is used within the anchor, add Alt text to the image.

### Accessible Form Instructions

1. Instruction inside the label

    ```html
    <label for="mobile">
        Mobile: <input type="text" id="mobile"/>
        <span>Include 10 Digit Mobile Number</span>
    </label>
    ```

1. Instructions using [`area-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-describedby_attribute)

    ```html
    <label for="mobile">
        Mobile: <input type="text" id="mobile" area-describedby="instruction">
        <span id="instruction">Include 10 Digit Mobile Number</span>
    </label>
    ```

1. Instructions using [`area-labelledby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-labelledby_attribute)

    ```html
    <label for="mobile" id="userMobile">
        Mobile: <input type="text" id="mobile" area-labelledby="userMobile instruction"/>
        <span id="instruction">Include 10 Digit Mobile Number</span>
    </label>
    ```

### Handling Error messages in Form Validation

1. Immediate form field validation

    > - Place the error messages inside the label
    > - Use [`area-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-describedby_attribute) to associate the error with the input.

2. on-submit form field errors

    - An error message should appear at the top of the form alerting users that there are errors. The focus must be taken to this error message.

    - The error message should list all the errors and they should be listed in the order that they occur.

### What is ARIA and why use it

[ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA) is an abbreviation for Accessible Rich Internet Applications.

ARIA allows web developers to apply specific HTML attributes to HTML elements. These ARIA attributes don't modify the appearance or the behavior of any HTML elements.
However, they do the following for assistive technologies only:

1. They add additional meaning to HTML elements.

1. It can modify the existing meaning of HTML elements.

1. Add additional labeling or descriptions to HTML elements.

1. Establish relationships between HTML elements.

1. They can inform assistive technologies that updates have occurred within specific areas of an HTML page.

### Importance of Role, States, and Properties in ARIA

ARIA is just a series of HTML attributes, which are classified as either role,

1. Role attributes allow developers to inform assistive technologies what type of widget it is.

    ```html
    <ul role="menu">
        <li>...</li>
    <ul>
    ```

    The above example indicates a widget has been defined using the role of Menu.

1. State attributes allow us to inform assistive technologies of what the current state of the widget is.

    ```html
    <div role="radiogroup">
        <input id="weekly" area-disabled="true" type="radio"><label for="weekly">Weekly</label>
        <input id="monthly" area-checked="true" type="radio"><label for="monthly">Monthly</label>
    </div>
    ```

    The above example indicates, the first `input` element has an attribute that informs assistive technologies that the element is disabled, whereas the second element has an attribute that informs assistive technologies that the element is in a checked state.

1. Property attributes allow us to inform assistive technologies the purpose of the element, or whether it has a relationship to another element.

    ```html
    <input area-describedby="format">
    <span id="format">(must be mm/dd/yyyy)</span>
    ```

    In the example above, the ARIA described-by attribute establishes a relationship between the input element and the additional content inside the span element.

    ```html
    <button aria-label="Close and return to balance">
        Close
    </button>
    ```

    In the example above, the button element has been given additional information for assistive technologies only.

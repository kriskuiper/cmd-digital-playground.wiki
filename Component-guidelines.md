# Component guidelines
On this page you'll find our guidelines in this project per component and some general best practices.
Each component will be documented with their own custom guideline.

Per component:
- Accessibility guidelines
- Semantics (from MDN)

<details>
  <summary><strong>Table of Contents</strong> (click to expand)</summary>

  <!-- toc -->
- [Component guidelines & general things](#component-guidelines---general-things)
- [Accessibility](#accessibility)
  * [Forms](#forms)
  * [Layout/readability](#layout-readability)
  * [Animation](#animation)
  * [Mobile/touch](#mobile-touch)
  * [Controls](#controls)
  * [Content](#content)
- [Semantics](#semantics)
  * [iets](#iets)
- [Screenshots](#screenshots)
  * [iets](#iets)

<!-- tocstop -->

</details>

# Accessibility

## Forms
- All inputs in a form are associated with a corresponding label element.   
Use a for/id pairing to guarantee the highest level of browser/assistive technology support.

- Use fieldset and legend elements where appropriate.   
Does your form contain multiple sections of related inputs? Use fieldset to group them, and legend to provide a label for what this section is for.

- Inputs use autocomplete where appropriate.   
Providing a mechanism to help people more quickly, easily, and accurately fill in form fields that ask for common information (for example, name, address, phone number). ted.

- Make sure that form input errors are displayed in list above the form after submission.   
This provides a way for assistive technology users to quickly have a high-level understanding of what issues are present in the form. This is especially important for larger forms with many inputs. Make sure that each reported error also has a link to the corresponding field with invalid input.

- Associate input error messaging with the input it corresponds to.   
Techniques such as using aria-describedby allow people who use assistive technology to more easily understand the difference between the input and the error message associated with it.

-  Make sure that error, warning, and success states are not visually communicated by just color.   
People who are color blind, who have other low vision conditions, or different cultural understandings for color may not see the state change, or understand what kind of feedback the state represents if color is the only indicator.
More about the usage of color is stated in 'best practices'.

## Layout/readability
-  Increase text size to 200%.   
Is the content still readable? Does increasing the text size cause content to overlap?

-  Double-check that good proximity between content is maintained.   
Use the [straw test](https://www.youtube.com/watch?v=S1j6CYT3kWA&feature=youtu.be) to ensure people who depend on screen zoom software can still easily discover all content.

- Use a simple, straightforward, and consistent layout.   
A complicated layout can be confusing to understand and use.

## Animation
- Ensure animations are subtle and not do not flash too much.   
Certain kinds of strobing or flashing animations will trigger seizures. Others may be distracting and disruptive, especially for certain kinds of cognitive disability.

## Mobile/touch
Things to check to best support different device form factors.

- Design mobile first   
- Test on mobile and tablet   
- Check that the site can be rotated to any orientation.   
Does the site only allow portrait orientation?

- Remove horizontal scrolling.   
Requiring someone to scroll horizontally can be difficult for some, irritating for all.

- Button and link icons can be activated with ease.   
It's good to make sure things like hamburger menus, social icons, gallery viewers, and other touch controls are usable by a wide range of hand and stylus sizes.

- Ensure sufficient space between clickable items in order to provide a scroll area.   
Some people who experience hand tremors have a very difficult time scrolling past clickable items which feature zero spacing.

## Controls
Controls are interactive elements such as links and buttons that let a person navigate to a destination or perform an action.

- Use the a element for links.   
Links should always have a href attribute, even when used in Single Page Applications. Without a href attribute, the link will not be properly exposed to assistive technology. An example of this would be a link that uses an onclick event, in place of a href attribute.

- Ensure that links are recognizable.   
Color alone is not sufficient to indicate the presence of a link. Underlines are a popular and commonly-understood way to communicate the presence of link content.

- Ensure that controls have :focus states.   
Visible focus styles help people determine which interactive element has keyboard focus. This lets them know that they can perform actions like activating a button or navigating to a link's destination.

- Use the button element for buttons.   
Buttons are used to submit data or perform an on-screen action which does not shift keyboard focus. See our template.

- Provide a skip link and make sure that it is visible when focused.   
A skip link can be used to provide quick access to the main content of a page or view. This allows a person to easily bypass globally repeated content such as a website's primary navigation, or persistent search widget.

- Identify links that open in a new window.   
Doing this will help people understand what will happen when activating the link. Ideally this information should be communicated in a way that is available to all users. While this technique is technically not required for compliance, it is an often-cited area of frustration for many different kinds of assistive technology users.

## Content
- Use plain language and avoid figures of speech, idioms, and complicated metaphors.  
Write content at an 8th grade reading level.

- Make sure that button, a, and label element content is unique and descriptive.   
Terms like "click here" and "read more" do not provide any context. Some people navigate using a list of all buttons or links on a page or view. When using this mode, the terms indicate what will happen if navigated to or activated.

- Use left-aligned text for left-to-right languages, and right-aligned text for right-to-left languages.   
Centered-aligned or justified text is difficult to read.

# Semantics
MDN things, will be added during/at the end of the project.

# Screenshots
- Screenshot of current components in the website (add near the end of the project)

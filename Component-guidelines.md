# Component guidelines & general things

On this page you'll find our guidelines in this project per component and some general best practices.
Each component will be documented with their own custom guideline.

Per component:
- Coding guidelines (scss, bem, etc)
- Semantics (vanuit MDN)
- Screenshot of current component

# Components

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
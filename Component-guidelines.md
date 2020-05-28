# Component guidelines & general things

On this page you'll find our guidelines in this project per component and some general best practices.
Each component will be documented with their own custom guideline.

#

Per component:
- Coding guidelines (scss, bem, etc)
- Semantics (vanuit MDN)
- Screenshot of current component

# Components
## Button

## Input field

## Form

## Header

## Navigation

# Best practices
## Images
* Make use of the right formats! For each case, make a based choice; PNG, JPEG, SVG, WebP?
* SVG is my go-to, ususally. Otherwise: PNG.
* Keep in mind that it is OUR problem as developers if (wonky or absent) images are causing any troubles, NOT the user's!
* Just use less images in general lol, less requests anyways.
* Respect the Save-Data HTTP header.
* Always use the alt- attributes, may always style 'em with css.
* In terms of semantical HTML; make use of the <img>-tag
* In terms of semantical CSS; make use of background-image

## Icons
* Use SVG or PNG for icons
* Don't use icon-fonts as hacks (some hacks like this might be convenient, but they're usually not the best)
* Make use of good font stacks
* Make fonts optional and test your fallbacks (even though our default font is Open Sans)

## Colors
* Try to use as much as high contrast as possible so text or blocks won’t blend too much into the background
* When graphs are displaying, be aware that a legend is usually based on color. Try to make use of patterns or shapes besides color-only as they can be distinguished too, even if the user is color blind.
* When selecting tickets for a show/performance or something similar that's relevant, and having to choose a seat, have the price/kind of seats distinguished by something other than color-only.
* Check the color contrast of your website with a plugin, website or something along those lines


Additional useful inspiration:
- https://www.uxmatters.com/mt/archives/2017/03/design-for-fingers-touch-and-people-part-1.php
- http://styleguides.io/examples.html
- https://loading.io/flexbox/
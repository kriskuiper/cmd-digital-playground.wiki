# ⛲  Progressive Enhancement

In this chapter we're gonna state a few standard web features that play a big role in web accessibility and performance.


<details>
  <summary><strong>Table of Contents</strong> (click to expand)</summary>
  <!-- toc -->

- [⛲  Progressive Enhancement](#---progressive-enhancement)
  * [Custom fonts](#custom-fonts)
  * [Examples](#examples)
      - [Icon fonts](#icon-fonts)
    + [Best practices](#best-practices)
    + [Why do this?](#why-do-this-)
    + [Tools](#tools)
  * [Color && Colorblindness](#color----colorblindness)
    + [Best practices](#best-practices-1)
    + [Why do this?](#why-do-this--1)
    + [Tools](#tools-1)
  * [Mouse/trackpad](#mouse-trackpad)
    + [Best practices](#best-practices-2)
    + [Why do this?](#why-do-this--2)
    + [Tools](#tools-2)
  * [Broadband](#broadband)
    + [Best practices](#best-practices-3)
    + [Why keep this in mind?](#why-keep-this-in-mind-)
    + [How to test?](#how-to-test-)
    + [Tools](#tools-3)
  * [Images](#images)
    + [Best practices](#best-practices-4)
    + [Why do this?](#why-do-this--3)
    + [Tools](#tools-4)
- [Javascript](#javascript)
    + [Best practices](#best-practices-5)
    + [Why do this?](#why-do-this--4)
    + [Tools](#tools-5)
  * [Cookies](#cookies)
    + [Best practices](#best-practices-6)
    + [Why do this?](#why-do-this--5)
    + [Tools](#tools-6)
  * [LocalStorage](#localstorage)
    + [Best practices](#best-practices-7)
    + [Why do this?](#why-do-this--6)
    + [Tools](#tools-7)

<!-- tocstop -->
</details>

## Custom fonts
> Icon fonts, for example, contain icons that probably will be used to describe the categories/index on a webpage. If the font isn't loaded though, it doesn't look good and the icons will probably be displayed as squares or random letters. A font may be taken offline aswell, you'll never know.

### Best practices
- Use SVG or PNG for icons
- Don't use icon-fonts as hacks (some hacks like this might be convenient, but they're usually not the best)
- Make use of good font stacks
- Make fonts optional and test your fallbacks 
- Try to make use of web safe fonts, and/or use them as fallbacks.


### Why do this?
- Not every browser will show the font like you intended it to show
- Content blockers exist
- Proxy browsers/feature phones exist
- Operating systems may display their default fonts instead
- Screen readers won't read the icons accurately anyways
- Not every standard/extension may be supported (TFF, WOFF?)


### Tools
- Turn your custom fonts off via either phone or browser settings

*****

## Color && Colorblindness
### Best practices
- Try to use as much as high contrast as possible so text or blocks won’t blend too much into the background
- When graphs are displaying, be aware that a legend is usually based on color. Try to make use of patterns or shapes besides color-only as they can be distinguished too, even if the user is color blind.
- When selecting tickets for a show/performance and having to choose a seat, have the price/kind of seats distinguished by something other than color-only.
- Check the color contrast of your website with a plugin, website or something along those lines
- Test your website on another screen

### Why do this?
- Not everyone sees the same colors in the exact same way
- Colorblindness
- Some e-readers only display in black and white
- Sunlight shining upon your screen
- Badly calibrated screens
- Apple's True Tone might be misbehaving


### Tools
- https://www.checkmycolours.com/#
- https://chrome.google.com/webstore/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg
- https://www.vice.com/nl/article/vbknv4/kleurenbind-chrome-extensie-plugin-kleurenblindheid
- https://github.com/btholt/postcss-colorblind


*****


## Mouse/trackpad

### Best practices
- As always, make sure you use neat, semantic HTML so the tab order will appear logical
- Pay attention to the correct usage of elements like `<a>`, `<button>`, `<input>`, `<select>` etc
- Don't try to 'fix' stuff with the usage of `tabindex`
- Apply `:focus` styles in css
- Don't go for ARIA-labels by default; go for correct coding by default

### Why do this?
- Not everyone owns a mouse (or trackpad)
- Not everyone is able or wants to use a mouse/trackpad
- Batteries may be empty
- If I angrily yeet my mouse across the room it would be nice to at least be able to use my pc until I can get a new one
- Broken arms don't go well with mouse sensitivity


### Tools
- Keyboard
- Or: head tilt! See input options @macbook.


*****

## Broadband
### Best practices
- Keep control over what’s loaded first and thus make sure that the critical content is displayed first
- Work with a Performance Budget
- Know the HTML parser (recognize blocking requests)
- Give the user feedback on the progress whilst loading
- Make use of a skeleton UI, for example


### Why keep this in mind?
- Not everyone has quick internet, at least not as quick as we (probably) have during development
- Sometimes your mobile says ‘not today’ and will only use 3G
- Mobile data running out
- Lots of people at big events, all on the same network
- WiFi on the train is still a lie
- Dataroaming abroad
- Some providers just suck

### How to test?
- Go to the devtools and examine the ‘network’ tab closely (throttling)
- Go to devtools and run Lighthouse under the ‘audit’ tab
- Take the train from Hoorn to Amsterdam and make sure to go via Zaandam


### Tools
- [https://developers.google.com/web/tools/chrome-devtools/profile/network-performance/network-conditions](https://developers.google.com/web/tools/chrome-devtools/profile/network-performance/network-conditions)
- [https://whatdoesmysitecost.com](https://whatdoesmysitecost.com/)
- [https://developers.google.com/speed/pagespeed/insights/](https://developers.google.com/speed/pagespeed/insights/)


*****


## Images

### Best practices
- Make use of the right formats! For each case, make a based choice; PNG, JPEG, SVG, WebP?
- SVG is my go-to, ususally. Otherwise: PNG.
- Keep in mind that it is OUR problem as developers if (wonky or absent) images are causing any troubles, NOT the user's!
- Just use less images in general lol, less requests anyways.
- Respect the Save-Data HTTP header.
- Always use the `alt`- attributes, may always style 'em with css.
- In terms of semantical HTML; make use of the `<img>`-tag
- In terms of semantical CSS; make use of `background-image`

### Why do this?
- Not every browser will show every image you're using!
- Some browsers block images
- Some plugins block images
- Some providers make use of 'smart' adaptions
- Support (SVG, WebP..)
- Images won't always load (due to the CDN being down or just generally unreachable)
- Not all users are able-visioned


### Tools
- Check if your site is still usable if you turn images off; Content settings > Don't show images
- Afbeeldingen - Resources
- Four years of page bloat:
http://www.soasta.com/blog/page-bloat-2015-web-performance-monitoring/
- The new Save-Data client hint HTTP header:
https://developers.google.com/web/updates/2016/02/save-data
- Google Chrome op Android komt nu ook met een image blocker:
http://www.theverge.com/2015/12/1/9827386/google-chrome-android-data-saver-image-blocking
- High performance images, Beautiful shouldn’t mean slow:
http://www.slideshare.net/guypod/high-performance-images-beautiful-shouldnt-mean-slow-velocity-eu-2015
- Styling alt (broken images): http://bitsofco.de/styling-broken-images/
- Responsive Images, Use Cases and Documented Code Snippets to Get You Started:
https://dev.opera.com/articles/responsive-images/
- PNG vs. GIF vs. JPEG vs. SVG:
http://stackoverflow.com/questions/2336522/png-vs-gif-vs-jpeg-vs-svg-when-best-to-use

*****


## Javascript

### Best practices
- Follow basic PE reason; try to make as much functionality of your website work as possible in HTML/CSS only, then enhance with JS.
- Try to 'do your JS magic' serverside as much as possibly and serve html to the client
- Sometimes bugs are appearing across different browsers; fallbacks should work well enough.
- Fallbackfallbackfallback --> <noscript>?
- Try to avoid using JS for hamburger menus
- Just try to avoid using hamburger menus in general, anyways.


### Why do this?
- I completely turn off JavaScript when I have already read 3 free newspaper articles and want to read a 4th one and usually forget about that when I switch tabs. Sometimes I spend 5 minutes on that other tab clicking on a button that won't work without JS.
- Koop will definitely turn off JavaScript
- That are probably the only two cases but it's a good practice to take the possibility into account due to other minor/'edge' cases
- CDN's, proxies, errors, adblockers, noScript plugin, content blockers etc may mess with your JS
- Parser will stop at an error anyways so booooooooo


### Tools
- quirksmode.org/js/contents
- molily.de/javascript-failure


*****


## Cookies
Server-side.

### Best practices
- Make use of other identifiers (ip, etc)
- Put into queryparam and read server-side
- Don't make essential functions rely on cookies/LS


### Why do this?
- Some people specified that they don't want to be tracked (User Settings & preferences)


### Tools
- DevTools or browserplugin/settings to turn of cookies.


*****


## LocalStorage
Client-side.

### Best practices
- Also save important data in sessions/cookies
- Don't put complete datasets into LocalStorage
- Try to use sessions by default, or other cloud storage to avoid data loss


### Why do this?
- You can't store more than 5mb anyways, and only in strings.
- Keep in mind that LS isn't very safe; possible to inject data via console


### Tools
- Browser tools/options (DevTools)

# Pattern Library Wiki

A developer's guide to using the pattern library

## Dynamic content

If the application has dynamically loaded content a jQuery event will tell all of the pattern library's scripts to reassess everything.  Just fire the `"dqpl:ready"` event like so:

```js
// content is now loaded so tell the pattern library...
var e = new Event('dqpl:ready');
document.dispatchEvent(e);
```

## Components

* [Badges](badges)
* [Buttons](buttons)
* [Checkboxes](checkboxes)
* [Definition Tooltips](definition-tooltips)
* [Fields](form-fields)
* [Links](links)
* [Option Menus](option-menus)
* [Radio Buttons](radio-buttons)
* [Selects](selects)

## Composites

* [Menu Navigation (side bar)](menu-navigation)
* [Modals](modals)
* [Top Bar](top-bar)
* [Skip Links](skip-links)

## Grid system
The pattern library comes with the flexbox grid system 'flexboxgrid' (it is included in `cauldron.css`).  You can read it's documentation [here](http://flexboxgrid.com/)

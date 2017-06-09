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

* [Badges](components/Badges.md)
* [Buttons](components/Buttons.md)
* [Checkboxes](components/Checkboxes.md)
* [Definition Tooltips](components/DefinitionTooltips.md)
* [Fields](components/Fields.md)
* [Links](components/Links.md)
* [Option Menus](components/OptionMenus.md)
* [Radio Buttons](components/RadioButtons.md)
* [Selects](components/Selects.md)

## Composites

* [Menu Navigation (side bar)](composites/MenuNavigation.md)
* [Modals](composites/Modals.md)
* [Top Bar](composites/TopBar.md)
    * [Skip Links](composites/top-bar/SkipLinks.md)

## Grid system
The pattern library comes with the flexbox grid system 'flexboxgrid' (it is included in `cauldron.css`).  You can read it's documentation [here](http://flexboxgrid.com/)

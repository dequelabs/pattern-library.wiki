# Links
Always use native anchors for links `<a />`

## What is needed?
Links can be standalone links or links within paragraphs.  In either case the `"dqpl-link"` class is needed.

__NOTE__: There is nothing different in the implementation for standalone links vs within paragraph ones...The context dictates how they will be styled - if the anchor is within a paragraph it will inherit the "within paragraph" styles.

## Example HTML
```HTML
<a class="dqpl-link" href="#">Standalone link</a>
<p>This is a paragraph with a<a class="dqpl-link" href="#">link</a>within it.</p>
```

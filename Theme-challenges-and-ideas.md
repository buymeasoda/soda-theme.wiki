Some notes about current Sublime Text 2 theme challenges, potential limitations, and general theme design questions that have come up while doing the work for the Soda Theme.

## Current Theme Challenges

> **DONE (Build: 2084)** Of all the details noted below, the one I'd desperately love to solve is the **text colour setting for the Find / Replace buttons**. I'm hoping it's just a matter of knowing the right setting class. Does one exist for styling this text?

The second biggest thing I'd like to fix is the **"Bookmark" and "Mark" icons** not being referenced or knowing the theme rules to manually specify them.

![Soda theme questions](http://buymeasoda.github.com/soda-theme/images/dev/soda-theme-questions.png?v=1)

![Text background colour](http://buymeasoda.github.com/soda-theme/images/dev/text-background-colour.png?v=1)

![Text field colours](http://buymeasoda.github.com/soda-theme/images/dev/text-field-colours.png?v=1)

![Button artifact](http://buymeasoda.github.com/soda-theme/images/dev/single-button-artifact.png)

![Quick panel issues](http://buymeasoda.github.com/soda-theme/images/dev/quick-panel-issues.png)

## Additional Configuration Options

Some features that I'd love to see exposed via the user configuration and theme system, or may already be available but I just don't know it yet.

### Sidebar files

Allow setting background images for "file" and "folder" rows in the sidebar.

### Sidebar animations

Ability to disable the sidebar animations.

### Font sizing

> **DONE (Build: 2084)** Is it possible to expose configuring of font sizes for different UI sections? For example, the ability to adjust the quick panel font sizes in the results list.

### Font rendering

> **DONE (Build: 2087)** Not sure if this is even a possibility, but being able to selectively specify text rendering with an inset style highlight, or drop shadow would be great.

## Clarification

There were some areas that I couldn't figure out where they applied. They may be left over artifacts from earlier  Sublime Text 1 / 2 work, or I might have missed the associated UI components.

### Unused / Unknown Images

I'm not entirely sure about the following images. As noted above, the "Mark" and "Bookmark" images don't appear to be loaded from the theme, or at least, the rules aren't present in the Default Theme that point to these files.

What is the difference between these two and which one is used for the "Mark" icon?

    dot.png
    circle.png

Are these used by any UI components, or are the left over images?

    row_collapsed.png
    row_expanded.png

### Quick Panel Background Right

The issue of the right border of the quick panel inner_margin not rendering may be related to the size of the text in the results rows because the right border renders correctly for the same style rules on the "Command Palette". 

With the typically long file paths in the quick panel search results, the result may be rendering the border outside of the hidden overflow on the right.
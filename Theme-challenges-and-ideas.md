Some notes about current Sublime Text 2 theme challenges, potential limitations, and general theme design questions that came up while doing the initial work for the Soda Theme.

## Current Theme Challenges

Off all the details noted below, the one I'd desperately love to solve is the **text colour setting for the Find / Replace buttons**. I'm hoping it's just a matter of knowing the right setting class. Does one exist for styling this text?

The second biggest thing I'd like to fix is the **"Bookmark" and "Mark" icons** not being referenced or knowing the theme rules to manually specify them.

![Soda theme questions](http://buymeasoda.github.com/soda-theme/images/dev/soda-theme-questions.png)

## Additional Configuration Options

Some features that I'd love to see exposed via the user configuration and theme system, or may already be available but I just don't know it yet.

### Sidebar files

Allow configuring a generic background image for "file" and "folder" rows in the sidebar.

Additionally, would be great to be able to set a layer texture background for the sidebar entries, based on the actual file type / extension. This would enable theme designers to create icons for different file types.

### Sidebar animations

Ability to disable the sidebar animations completely or optionally configure them with different values (including no animation).

### Font sizing

Is it possible to expose configuring of font sizes for different UI sections? For example, the ability to adjust the quick panel font sizes in the results list. Another typography setting I would like to tweak is the text tracking (space between the letters). The tracking is quite loose on the tab titles, would be good to be able to tighten it up a bit.

### Font rendering

Not sure if this is even a possibility, but being able to render text with an inset style highlight, or drop shadow would be great.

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
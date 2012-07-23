# Troubleshooting

Below are some common troubleshooting steps if you are experiencing display problems when applying a new theme.

## Entire Theme Displays Red

If you have copied the Soda Theme folder to the wrong location, the theme will not be able to load its assets and you will see red backgrounds for all components.

To fix this issue, make sure the theme located inside the Sublime Text `Packages` directory with the correct folder name. You can find the `Packages` directory by using the menu item `Preferences -> Browse Packages...`.

An incorrectly loaded theme will look similar to the screenshot below:

![Broken theme](http://buymeasoda.github.com/soda-theme/images/dev/broken-theme.png)

## Some Components Display Red

During theme upgrades, if a theme asset has changed names or was moved (or removed), it is possible that Sublime Text's dynamic theme reloading may not pick up the change cleanly and consider the asset missing.

In those cases you would see a red background for just the affected components.

To correct this issue, you need to "force refresh" the theme. The simplest way to do that is to shut down Sublime Text and then restart it, which will work in most circumstances.

If that still doesn't correct the asset references issue, another technique that will flush the theme is to deactivate, then reactivate the theme and restart Sublime.

## Changing Theme Causes Rendering Issues

When you change your theme, Sublime Text does its best to dynamically load and apply the new theme. There are many cases where theme backgrounds may not be redrawn fully or updated correctly via the dynamic reload mechanism.

The simplest way to ensure that a theme is rendered properly, or to correct any visual artifacts after changing a theme reference is to shut down and restart sublime after making a theme change.
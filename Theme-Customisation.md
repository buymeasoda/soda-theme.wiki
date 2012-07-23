# Theme Customisation

Sublime Text makes it easy to extend and customise an existing theme without the need to duplicate or modify the original theme files.

This feature is very useful for tweaking a theme to suit your personal preferences or working style. User customised theme rules are separate from the base theme, reducing unnecessary maintenance or lost changes when upgrading the original theme.

## Customisation Setup

To begin customising an existing theme, create a file in your `User` folder (located in the Sublime Text `Packages` directory) with the same name as the theme file you are extending.

For example, to customise `Soda Dark`, create an empty file called `Soda Dark.sublime-theme` in your `User` folder.

From this point, any valid theme rules you place in this file will automatically be applied by Sublime Text when the related theme is active.

## Applying Theme Rules

Changes contained in user theme files are applied after the base theme file has been processed. This allows you to tweak existing theme attributes, override default values or introduce new styles into the base theme.

Theme files use a JSON like structure to organise rules and settings. At a minimum, the file requires an outer array wrapper to contain the set of rules.

Theme sections are grouped within brace blocks `{}` and defined by the `class` property. Rules within each section are configured using comma separated key / value assignments.

### Basic User Theme Structure

    [
        {
            "class": "name_of_theme_component",
            "configurable_property": "desired_value",
            "anoter_property": "desired_value"
        },
        {
            "class": "another_theme_component",
            "configurable_property": "desired_value"
        }
    ]

### User Theme Example

In the following sample code, we will set a new height for the UI tabs to demonstrate how a user theme can easily adapt Soda Theme to specific tastes.

For example, some people prefer short tabs to minimise their screen real estate, while others like tall tabs to improve usability with the mouse. A user theme customisation is a great way to adjust this element, and is much simpler than creating or maintaining a complete theme.

Let's make the square tabs as small as they can be while still looking good:

    {
        "class": "tabset_control",
        "tab_height": 20
    }

Alternatively, if you prefer taller square tabs, we can easily do that too:

    {
        "class": "tabset_control",
        "tab_height": 35
    }

These example values would be slightly different for the classic tabs as those have additional margins around the tabs.

An example of shrinking the classic tabs where we also reduce the tab bar margin would look something like:

    {
        "class": "tabset_control",
        "settings": ["soda_classic_tabs"],
        "content_margin": [3, 0, 3, 3],
        "tab_height": 23
    }

Another theme feature that isn't in the core of Soda Theme but could quickly be added to a user theme is the colouring of tab label text to a distinct colour when there are unsaved changes.

To colour dirty tab labels with a distinctive blue colour, add the following to your user theme file:

    {
        "class": "tab_label",
        "parents": [{"class": "tab_control", "attributes": ["dirty"]}],
        "fg": [20, 100, 220]
    }

Or if you prefer your dirty tabs to have red labels, you could use:

    {
        "class": "tab_label",
        "parents": [{"class": "tab_control", "attributes": ["dirty"]}],
        "fg": [220, 0, 0]
    }

## Share Your Customisations

Please continue to make suggestions, raise tickets or send a pull requests for any changes that you feel would be beneficial to the majority of users so they can be added to the core of Soda Theme.

However, if your customisations appeal to a smaller sub-set of users, the user theme feature is a convenient way to tweak aspects of Soda Theme for your installation without relying on the code changing in the main line. It is also a great way to share your changes with other users to help them adjust their own setup.

Happy tweaking.
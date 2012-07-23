PLEASE NOTE: In a previous update, the Soda theme folder location was moved to `Packages` from `Packages/User`.

In my initial research, I concluded that the `Packages/User` folder was the correct location for custom themes, but after talking with the forum members and Jon, this turns out to be incorrect, so the theme has been moved to `Packages` which is the correct, canonical location for themes.

If you were an early adopter and had cloned the theme into the `Packages/User` folder, when you update to the version that expects the theme folder to be in `Packages`, you will temporarily experience a broken theme with red backgrounds. 

The fix is simple, to correct the issue:

1. [Watch this video](http://www.youtube.com/watch?v=vKj4upY1VYI) (it describes the situation better than I ever could)
2. Move the `Theme - Soda` folder to `Packages`

Now that the correct location for themes has been locked in, the issue won't occur again.

See [GitHub: Theme location issue](https://github.com/buymeasoda/soda-theme/issues/10) and [Sublime Forum: Theme location discussion](http://www.sublimetext.com/forum/viewtopic.php?f=2&t=2471&start=50#p11550) for more details.

For the curious, the red occurs when Sublime Text 2 is not able to correctly locate and load the theme assets. An incorrectly located theme will look something like the following screenshot:

![Broken theme](http://buymeasoda.github.com/soda-theme/images/dev/broken-theme.png)
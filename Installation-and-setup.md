# Installation and setup

## Requirements

- Moodle 5.2 and above.
- The Boost theme (included with Moodle).
- On Moodle 5.3 the theme uses the classic main menu, not the new one introduced in 5.3.

## Install

1. Download the theme from the [releases page](https://github.com/f-acedo/moodle-theme_accessible/releases).
2. Install it from *Site administration > Plugins > Install plugins*, or copy it into `public/theme/accessible`.
   The folder must be named `accessible`: a ZIP downloaded from GitHub unpacks with a different name, so rename the
   folder first.
3. Finish the installation from *Site administration > Notifications*.

There is no build step: no Grunt, npm or webpack.

## Choose how your users get it

**As the site theme.** Everyone sees Accessible. Set it in *Site administration > Appearance > Themes*.

**As a user choice (recommended).** Your site keeps its own theme, and the people who need Accessible choose it.

1. Turn on **Allow user themes** in *Site administration > Appearance > Advanced theme settings*.
2. Each user picks Accessible in their preferences. They can switch back from the same page.

## A login link that opens Accessible

When Accessible is a user choice, the login page uses the site theme. To give users a login page in Accessible:

1. Turn on **Allow theme changes in the URL** (*Site administration > Appearance > Advanced theme settings*).
2. Share `https://your.site/login/index.php?theme=accessible`.

Accessible then stays until the user logs out. This setting has a trade-off: read
[A login link that opens Accessible](https://github.com/f-acedo/moodle-theme_accessible/blob/main/docs/en/accessible-theme-guide.md#a-login-link-that-opens-accessible) in the guide before turning it on.

## Site defaults and checks

- **Site defaults** for font, text size, spacing, contrast, motion and focus are in the theme settings.
- The **Information** tab of the theme settings has a colour vision test image, font specimens, licences and a
  support summary you can copy into a bug report.
- A **status check** in *Reports > System status* warns when users cannot choose the theme or their options.

More detail: [Installation and configuration](https://github.com/f-acedo/moodle-theme_accessible/blob/main/docs/en/accessible-theme-guide.md#17-installation-and-configuration) and
[Features for administrators](https://github.com/f-acedo/moodle-theme_accessible/blob/main/docs/en/accessible-theme-guide.md#11-features-for-administrators) in the guide.

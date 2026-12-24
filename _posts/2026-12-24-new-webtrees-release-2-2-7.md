---
layout: post
title:  "webtrees 2.2.7 released"
date:   2026-12-24
sitemap:
priority: 0.7
---

webtrees 2.2.7 is now available for [download](https://github.com/fisharebest/webtrees/releases/download/2.2.7/webtrees-2.2.7.zip).

This release fixes several security issues and adds compatibility with PHP 8.6.
We recommend that all users upgrade.
Thanks to Santosh Kumar Puppala and M4ru-0x03 for reporting two of these issues.

The main changes are:

* Changing your password now logs you out of all other sessions
* Session cookies are no longer shared with subdomains
* Fix a bug where changing settings for one family tree could affect all trees
* Preserve spaces and blank lines when editing notes and shared notes
* Fix the option to hide GEDCOM errors so that known fields remain visible
* Fix missing OpenStreetMap tiles and slideshow images
* Fix the bot blocker on servers with custom error pages
* Fix the `tree` command so that it can find existing family trees

See the [change log](https://github.com/fisharebest/webtrees/compare/2.2.6...2.2.7) for details.

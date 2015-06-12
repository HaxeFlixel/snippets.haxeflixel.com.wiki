There are a couple of ways you can contribute to this project.

# Suggestions

If you just have a suggestion for a demo, or something that think should be changed or added, add a [New Issue](https://github.com/SeiferTim/haxeflixel-mechanics/issues) describing your suggestion, and we can discuss it and/or implement it, if it makes sense.

# Basics

* Everything in the site should be sorted by complexity, whenever possible, with the simplest items at the top, and more complex items further down.
* Concepts and Proofs use Front Matter to be rendered properly. Each file must contain the following front-matter at the top of the file:
```md
---
title: Title        # The pages title
order: 1            # {the position in the list it should show up}
tags: [tag1, tag2]  # tags that this page should be grouped under
complexity: 1       # 1 (Beginner), 2 (Medium), or 3 (Advanced) for how complex this item is 
---
```
* You may use [Jekyll's Liquid Tags](http://jekyllrb.com/docs/templates/) in your pages.
* When mentioning a HaxeFlixel API term, you should use the "api" tag:


```md
{% api flixel.FlxObject.overlaps() %}
```
Will render as "FlxObject.overlaps()" with a tooltip, and a link to the [HaxeFlixel API](http://api.haxeflixel.com/)

# Contributing Concepts, Proofs, and Demos

If you would like to add your own content to the site, we have tried to make the process as easy as possible, but there are some guidelines that must be followed.




## Concepts

Concepts are high-level 'ideas' that can be broken down into a few, smaller proofs. Before adding a new Concept, ask yourself if it is appropriate. Concepts should never be too broad ("Game"), or too specific ("Camera Flash"). There should never be any duplicates. If in doubt, create an issue and discuss it, first.


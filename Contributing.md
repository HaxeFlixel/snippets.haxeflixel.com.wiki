There are a couple of ways you can contribute to this project.

# Suggestions

If you just have a suggestion for a demo, or something that think should be changed or added, add a [New Issue](https://github.com/SeiferTim/haxeflixel-mechanics/issues) describing your suggestion, and we can discuss it and/or implement it, if it makes sense.

# Basics

* Everything in the site should be sorted by complexity, whenever possible, with the simplest items at the top, and more complex items further down.
* Files should be places in their appropriate folders ('_concepts' for Concepts, '_proofs' for Proofs), and their filename should be the page's title, [slugified](https://en.wikipedia.org/wiki/Semantic_URL#Slug), with '.md' as the extension.
 * Example: `_proofs/1-to-1-collision.md`
* Concepts and Proofs use Front Matter to be rendered properly. Each file must contain the following front-matter at the top of the file:
```md
---
title: Title        # The pages title
order: 1            # {the position in the list it should show up}
tags: [tag1, tag2]  # tags that this page should be grouped under
complexity: 1       # 1 (Beginner), 2 (Medium), or 3 (Advanced) for how complex this item is 
---
```
* Although we strongly encourage using Markdown for your pages, you *can* use HTML if it is absolutely necessary.
* To add a code block, use 3 backticks ('`').
 * Example:

<pre>
    ```haxe
    FlxG.collide(objectA, objectB, callback);
    ```
</pre>

* You may use [Jekyll's Liquid Tags](http://jekyllrb.com/docs/templates/) in your pages.
* When mentioning a HaxeFlixel API term, you should use the "api" tag, which will format the term and add a tooltip and link to the [HaxeFlixel API](http://api.haxeflixel.com/)

Example | Result | Links To
--------- | ------- | -------
`{% api flixel.FlxObject %}` | "FlxObject" | [->](http://api.haxeflixel.com/flixel/FlxObject.html)
`{% api flixel.FlxObject.velocity %}` | "velocity" | [->](http://api.haxeflixel.com/flixel/FlxObject.html#velocity)
`{% api flixel.FlxObject.overlaps() %}` | "FlxObject.overlaps()" | [->](http://api.haxeflixel.com/flixel/FlxObject.html#overlaps)
`{% api flixel.FlxObject.ANY %}` | "FlxObject.ANY" | [->](http://api.haxeflixel.com/flixel/FlxObject.html#ANY)

# Contributing Concepts, Proofs, and Demos

If you would like to add your own content to the site, we have tried to make the process as easy as possible, but there are some guidelines that must be followed.

## Concepts

Concepts are high-level 'ideas' that can be broken down into a few, smaller proofs. Before adding a new Concept, ask yourself if it is appropriate. Concepts should never be too broad ("Game"), or too specific ("Camera Flash"). There should never be any duplicates. If in doubt, create an issue and discuss it, first.

The Concept's page itself should give a brief synopsis of the Concept. [Example](https://raw.githubusercontent.com/SeiferTim/haxeflixel-mechanics/master/_concepts/movement.md)

## Proofs

Proofs are specific, detailed examples of one element of the Concept. Each proof must also contain the Front Matter variable, `concept`, which should match the parent Concept. You may also, optionally, include the `seealso` variable, if you wish, to add a list of links to other pages.

```md
---
title: Title         # the Title of this Proof
concept: Concept     # the Title of the parent Concept, for example "Movement"
order: 1             # the position of this Proof
tags: [tag1, tag2]   # which tags to group this Proof under
complexity: 1        # the complexity of this Proof: 1 (Beginner), 2 (Medium), 3 (Advanced)
seealso: [Concept/Proof, Concept2]
---
```

Each Proof should start with a synopsis of what it is meant to be explaining, and then must have at least one block of simple, sample code, demonstrating the proof. It may have more, if necessary (but you should consider breaking it up into multiple Proofs). The sample code(s) should be very, very basic, only showing the absolute bare minimum to explain how the Proof works.

Each Proof *must* have 1 (and only 1) Demo associated with it.

## Demos


# plone.patternslib concepts

---- under development ----

## Idea

plone.patternslib is meant to be a drop in component which provides a pre-compiled version of patternslib (http://patternslib.com) for use in Plone. 

Plone 5 already uses a similar js framework called mockup (which is derived from patternslib), so there is some overlap and conflict when installing both in parallel. plone.patternslib is meant to avoid these conflicts and wants to provide only additional patterns which are not present in Plone already.

## How to use plone.patternslib?

- Add plone.patternslib to your egg section in buildout
- Start plone and access /Plone/@@pat-switch. It worked if you can click the buttons and the colour changes.
- Look at the examples to get an idea of the available patterns
- Take a look at pysailors talk from ploneconf2016, he shows what is possible :)

## How to develop plone.patternslib?

The plone.patternslib package contains 
- a compiled bundle of patterns (static/patterns-compiled.js) which runs in Plone 5
- the necessary registration to make it show up in the resource registry
- Browser views that demo the current functionality
- Configuration files necessary to download and compile a new bundle of patterns.
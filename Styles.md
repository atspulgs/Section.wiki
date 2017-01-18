## Styles
I have tried to leave as much open for the styling. So the only styles that were absolutely needed for the function are added to the elements directly. You can adjust some of them via the options provided in the javascript itself.
As for the rest of it, simply create styles in your style sheets for the following classes:
* _section
* _section_title
* _section_content

Although the names should be unique enough to not mess with other styles, you should still be careful. I would use a more specific selectors, such as:
* div[class~="_section"]
* #mySectionedContent>div[class~="_section"] where "mySectionedContent" is an id of the parent of the sections.
* div[class~="_section"]>div[class~="_section_title"]
* #mySectionedContent>div[class~="_section"]>div[class~="_section_content"] where "mySectionedContent" is an id of the parent of the sections.

Note: currently the code will not check for minimum and maximum heights so adding them may break the functionality. This is something I plan to add in the future.

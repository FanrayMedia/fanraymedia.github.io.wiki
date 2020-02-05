Fanray provides Shortcodes to help with complex content input, such as Source code and YouTube videos.

[TOC]

## Source Code

The Source Code shortcode uses [SyntaxHighlighter](https://github.com/syntaxhighlighter/syntaxhighlighter) to highlgith source code, here are the [supported languages](http://alexgorbatchev.com/SyntaxHighlighter/manual/brushes/). For example, to post C# code

[code lang=text]
[code lang=cs]
paste your code here...
[/code]
[/code]

The following attributes are supported
- `highlight`: (comma-seperated list of numbers) - You can list the line numbers you want to be highlighted.
[code lang=text]
  [code lang=cs highlight=1,3]
  your source code line 1 and 3 will be highlighted
  [/code]
[/code]  
- `gutter`: (true/false) - If false, the line numbers on the left side will be hidden. Defaults to true.
[code lang=text]
  [code lang=cs gutter=false]
  you won't see line numbers on the left
  [/code]
[/code]
- `firstline`: (number) - Use this to change what number the line numbering starts at. It defaults to 1.
[code lang=text]
  [code lang=cs firstline=87]
  the line number on the left starts at 87
  [/code]
[/code]
- `htmlscript`: (true/false) - If true, any HTML/XML in your code will be highlighted. This is useful when you are mixing code into HTML, such as razor content. Defaults to false. Only works with certain languages. Don't use this attribute when lang is already html or xml.
[code lang=text]
  [code lang=cs htmlscript=true]
  paste your cshtml code here
  [/code]
[/code]

## YouTube

To post a youtube video, get the video's url, any of the two formats will do.

[code lang=text]
[youtube https://www.youtube.com/watch?v=MNor4dYXa6U]
[/code]

or

[code lang=text]
[youtube https://youtu.be/MNor4dYXa6U]
[/code]

To embed the video with default width and height (560 x 315)

[code lang=text]
[youtube https://www.youtube.com/watch?v=MNor4dYXa6U]
[/code]

To specify the width and height explicitly

[code lang=text]
[youtube https://www.youtube.com/watch?v=MNor4dYXa6U&w=800&h=400]
[/code]

To specify the width only

[code lang=text]
[youtube https://www.youtube.com/watch?v=MNor4dYXa6U&w=800]
[/code]

To start at a certain point in the video, convert the time of that point from minutes and seconds to all seconds, then add that number as shown (using an example start point of 1 minute 15 seconds)

[code lang=text]
[youtube https://www.youtube.com/watch?v=MNor4dYXa6U&start=75]
[/code]

<span class="prev">[[SEO]]</span>
<span class="next">[[Architecture]]</span>
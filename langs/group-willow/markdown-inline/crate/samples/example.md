Inline Markdown supports *emphasis*, **strong emphasis**, `code spans`,
[links](https://example.com), and <https://example.com>.

_Underscores can emphasize text_, while ~~tildes mark strikethrough~~.
Escapes such as \*literal asterisks\* remain plain text.

Images can appear inline: ![an example](https://example.com/image.png).
Reference links use [a label][reference] and [a shortcut reference][].

[reference]: https://example.com/reference "Reference title"

Email autolinks include <hello@example.com>.
Entities such as &amp; and &#35; can occur in normal text.

Inline HTML may contain <span class="label">a label</span>.
Hard line breaks can be written with two trailing spaces.  
The following line is part of the same paragraph.

Backslash escapes include \[brackets\], \(parentheses\), and \#hashes.
Nested formatting combines **strong and *emphasized* text**.
Code spans preserve `punctuation * without parsing it`.

Autolinks may also use protocols such as <mailto:hello@example.com>.
Inline content can include normal words, punctuation, and numbers like 42.
The parser exposes these constructs for syntax highlighting.
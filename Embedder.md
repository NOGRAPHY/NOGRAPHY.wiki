The <code>Embedder</code> takes the binary representation of a <em>secret text</em>, a <em>dummy text</em> and a predefined <em>codebook</em>.
It outputs a file which shows the <em>dummy text</em> in a clear and readable matter. However, in the resulting file the glyphs of the <em>dummy text</em> contain information
of the <em>secret text</em>, which is not readable with the naked eye.

### Existing Fonts

Here we'll discuss the functionality, where we rely on already existing fonts in the <em>codebook</em>.

This module uses <a href="https://www.latex-project.org/">LaTeX</a>, a document preparation system, for generating the documents.
By using the Python library <a href="https://github.com/JelteF/PyLaTeX">PyLaTeX</a> the generation is automated.

In this implementation the <a href="https://github.com/steganographie-HTWG/steganographie/blob/7beabbf0527fbb1fce36f034619808f17a3fbce0/embedder/embedder.py#L5"><em>codebook</em></a> maps already existing fonts to integers.
The selection of the predefined fonts is related by the availability as a package in LaTeX and by the similarity to the other fonts. The default font, which does not contain any embedded message, is set to <a href="https://ctan.org/pkg/lm">Latin Modern</a>.

The embedding itself is done by iterating over every character of the <em>dummy text</em>. If the current character is a lower- or uppercase ASCII character (a-z & A-Z) and the list of binary representation chunks of the <em>secret text</em> is
not empty, the algorithm pops the first chunk of the binary representation chunks and looks up the corresponding font in the <em>codebook</em>. Then the algorithm appends the current ASCII character to the output LaTeX document and sets its font
to the determined font. If the current character is not an ASCII character (i.e. <code>.</code> <code>6</code> <code>ö</code>), this character gets appended to the LaTeX document with a default font.
Furthermore, if the list of binary representation chunks is empty, because it is already fully embedded, the rest of the <em>dummy text</em> also gets appended to the LaTeX document with a default font.

The resulting LaTeX document can then be compiled to a PDF document. 
The <code>Embedder</code> takes the binary representation of a <em>secret text</em> from the <code>Encoder</code>, a determined <em>dummy text</em> and the predefined <em>codebook</em> as input. It outputs a file which shows the representation of the given <em>dummy text</em> in a clear and readable matter. In the resulting file the glyphs of the <em>dummy text</em> contain the encoded information of the <em>secret text</em>, which are not noticeable with bare eyes.

This module uses <a href="https://www.latex-project.org/">LaTeX</a>, a document preparation system, for generating output documents.
By using the Python library <a href="https://github.com/JelteF/PyLaTeX">PyLaTeX</a> the text document generation process was automated.

In our implementation the <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5"><em>codebook</em></a> maps already existing fonts to its specific integer representation.
The selection of the predefined fonts is related to the availability as a package in LaTeX and also determined by the similarity to the other chosen fonts. The default font, which does not contain any embedded message and acts as a stop sign for the decoding process, is set to <a href="https://ctan.org/pkg/lm">Latin Modern</a>.

The fonts used for embedding information are the following.

* [Charter](https://tug.org/FontCatalogue/charterbt/)
* [Clara](https://tug.org/FontCatalogue/clara/)
* [Fourier](https://tug.org/FontCatalogue/utopia-fouriermath/)
* [Gyre Bonum](https://tug.org/FontCatalogue/texgyrebonum/)
* [Gyre Pagella](https://tug.org/FontCatalogue/texgyrepagella/)
* [Gyre Schola](https://tug.org/FontCatalogue/texgyreschola/)
* [Gyre Termes](https://tug.org/FontCatalogue/texgyretermes/)
* [Tinos](https://tug.org/FontCatalogue/tinos/)

The embedding process itself is done by iterating over every given character of the <em>dummy text</em>. If the current character is a lower- or uppercase character (a-z & A-Z) and the list of binary representation chunks from the <em>secret text</em> is
not empty, the algorithm pops the first chunk of the binary representation chunks and looks up the corresponding font from the <em>codebook</em>. Then the algorithm appends the current ASCII character to the output LaTeX document and sets its font to the determined font.

If the current character is not a supported character (e.g. <code>.</code> <code>6</code> <code>ö</code>), this character gets appended to the LaTeX document with the defined default font <em>Latin Modern</em>.
Furthermore, if the list of binary representation chunks is empty, because the list content is already fully embedded, the rest of the <em>dummy text</em> also gets appended to the LaTeX document with the default font.

The resulting LaTeX document can then be compiled to a PDF document or saved as a PNG image. 
<p style="text-align:center" id="embedding-diagram">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Embedding/embedding_diagram.png">
<br>
Figure 1. The conceptual procedure of embedding a <em>secret text</em> into a <em>dummy text</em>.
</p>

<p>
The procedure of embedding texts needs three different input parameters and outputs a single output.
The inputs are called <em>secret text</em>, <em>dummy text</em> and a <em>codebook</em>, while the output is called <em>embedded text</em>. The <em>secret text</em> is a string,
which gets embedded into the string <em>dummy text</em>. This means that the output <em>embedded text</em> contains a visual representation of the <em>dummy text</em> including the <em>secret text</em> in a hidden matter.

The figure above shows the general procedure of the embedding functionality of nography. It consists of the two modules
<a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Encoder"><code>Encoder</code></a> and <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Embedder"><code>Embedder</code></a>.

The <code>Encoder</code> takes the <em>secret text</em> and converts it to its binary representation. This gets passed to the <code>Embedder</code> along with a
<em>dummy text</em> and a <em>codebook</em>. The <em>dummy text</em> is a text in any kind of form which gets displayed in the output as discussed earlier.
The <em>codebook</em> is a lookup table which maps the binary representation of the <em>secret text</em> into the glyphs of the <em>dummy text</em>.
</p>

<p style="text-align:center">
<a href="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Embedding/Hobbit_HelloWorld_existing_fonts_bw.png">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Embedding/Hobbit_HelloWorld_existing_fonts_bw.png"/>
</a>
<br>
Figure 2. Resulting image of the embedding procedure.
</p>

<p>
The image above is a result of the embedding procedure. The used <em>dummy text</em> is an excerpt from the fantasy novel "The Hobbit, or There and Back Again"
by J. R. R. Tolkien and as <em>secret text</em> the string <code>Hello World</code> was used. The embedding of this image used existing fonts to embed the <em>secret text</em>.
Looking at the image in a closer manner this gets obvious. To illustrate where the <em>secret text</em> is embedded, nography is capable to paint different glyphs in different colors.
</p>

<p style="text-align:center">
<a href="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Embedding/Hobbit_HelloWorld_existing_fonts_colored.png">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Embedding/Hobbit_HelloWorld_existing_fonts_colored.png"/>
</a>
<br>
Figure 2. Resulting image of the embedding procedure, with colored glpyhs, to represent where the <em>secret text</em> is embedded.
</p>

<p>
This image shows the result of the same input parameters as above, however the glyphs, which contain the <em>secret text</em>, are now colored.
Each color is a representation of a byte. The <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5"><em>codebook</em></a>
shows the information about which font and which color was used. Meaning: a byte with the value of <code>0</code> will be represented by a glyph with the font
<a href="https://tug.org/FontCatalogue/texgyretermes/">Gyre Termes</a> and the color blue. Further representations can be looked up in the
<a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5"><em>codebook</em></a>.
</p>

<p>
'TODO'
change placeholder to dummy text 
</p>

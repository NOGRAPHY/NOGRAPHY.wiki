<p align="center" id="embedding-diagram">
    <img src="https://raw.githubusercontent.com/steganographie-HTWG/steganographie/master/doc/wiki/overview/embedding_diagram.png" height="300">
</p>

<p>
The procedure of embedding texts needs three different input parameters and outputs a single output.
The inputs are called <em>secret text</em>, <em>dummy text</em> and a <em>codebook</em>, while the output is called <em>embedded text</em>. The <em>secret text</em> is a string, which gets embedded into the string <em>dummy text</em>. This means that the output <em>embedded text</em> contains a visual representation of the <em>dummy text</em> including the <em>secret text</em> in a hidden matter.

The figure above shows the general procedure of the embedding functionality of nography. It consists of the two modules <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Encoder"><code>Encoder</code></a> and <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Embedder"><code>Embedder</code></a>.

The <code>Encoder</code> takes the <em>secret text</em> and converts it to its binary representation. This gets passed to the <code>Embedder</code> along with a <em>dummy text</em> and a <em>codebook</em>. The <em>dummy text</em> is a text in any kind of form which gets displayed in the output as discussed earlier. The <em>codebook</em> is a lookup table which maps the binary representation of the <em>secret text</em> into the glyphs of the <em>dummy text</em>.
</p>

<img src="https://raw.githubusercontent.com/steganographie-HTWG/steganographie/master/doc/wiki/overview/embedding_diagram.png" style="width: 50px; height: 100px; object-fit: cover;"/>

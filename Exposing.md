<p align="center" id="embedding-diagram">
    <img src="https://raw.githubusercontent.com/steganographie-HTWG/steganographie/master/doc/wiki/Exposing/exposing_diagram.png">
</p>

<p>
The procedure of exposing embedded texts needs two input parameters and outputs a single output.
The inputs are called <em>embedded text</em> and <em>codebook</em>, while the output is the <em>secret text</em>.
The <em>embedded text</em> is the output of the <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Embedding"><code>Embedder</code></a>,
a document with a <em>dummy text</em> and a embedded <em>secret text</em>. The <em>codebook</em> is a mapping of integers to fonts - further information can be <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Embedder">here</a>.
The output is the determined <em>secret text</em> in form of a string.

The figure above shows the main functionality of exposing <em>secret texts</em> implement in nography.
It consists of the three modules <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Optical-Character-Recognition-(OCR)"><code>OCR</code></a> (Optical Character Recognition), <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Convolutional-Neural-Network-(CNN)"><code>CNN</code></a> (Convolutional Neural Network) and <a href="https://github.com/steganographie-HTWG/steganographie/wiki/Decoder"><code>Decoder</code></a>.

The <code>OCR</code> module takes the <em>embedded text</em> in form of an image or PDF and recognizes and extracts every glyph in the file.
</p>

<table>
    <tr>
        <td>
            <img src="https://raw.githubusercontent.com/steganographie-HTWG/steganographie/master/doc/wiki/Exposing/ocr_boxes.png" width="300" height="300">
        </td>
        <td>
            <img src="https://raw.githubusercontent.com/steganographie-HTWG/steganographie/master/doc/wiki/Exposing/ocr_glyphs.png" width="300" height="300">
        </td>
    </tr>
</table> 


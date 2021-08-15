<p style="text-align:center" id="exposing-diagram">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Exposing/exposing_diagram.png">
<br>
Figure 1. The conceptual procedure of exposing a <em>secret text</em> out of an image with an embedded text.
</p>

<p>
The procedure of exposing embedded texts needs two input parameters and outputs a single output.
The inputs are called <em>embedded text</em> and <em>codebook</em>, while the output is the <em>secret text</em>.
The <em>embedded text</em> is the output of the <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Embedding"><code>Embedder</code></a>,
a document with a <em>dummy text</em> and a embedded <em>secret text</em>. The <em>codebook</em> is a mapping of integers to fonts - further information can be <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Embedder">here</a>.
The output is the determined <em>secret text</em> in form of a string.

The figure above shows the main functionality of exposing <em>secret texts</em> implement in nography.
It consists of the three modules <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Optical-Character-Recognition-(OCR)"><code>OCR</code></a> (Optical Character Recognition), <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Convolutional-Neural-Network-(CNN)"><code>CNN</code></a> (Convolutional Neural Network) and <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Decoder"><code>Decoder</code></a>.

The <code>OCR</code> module takes the <em>embedded text</em> in form of an image or PDF and recognizes and extracts every glyph in the file.
</p>

<table style="margin-left: auto; margin-right: auto;">
    <tr>
        <td>
            <a href="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Exposing/ocr_boxes.png">
            <img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Exposing/ocr_boxes.png" width="300" height="300">
            </a>
        </td>
        <td>
            <a href="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Exposing/ocr_glyphs.png">
            <img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Exposing/ocr_glyphs.png" width="300" height="300">
            </a>
        </td>
    </tr>
</table>

<p style="text-align:center">
Figure 2. Left image: Glyphs recognized using <code>OCR</code> bounded in blue frames. Right: Glyphs extracted and cropped into a fixed size and width.
</p>

<p>
The images above illustrate the procedures of the <code>OCR</code> module. It first recognizes the characters in the <em>embedded text</em> as displayed in the left image.
Each character gets extracted and converted into fixed width and height. The right image shows an excerpt of the extracted and resized imags.

This list of glyph images gets passed to the module <code>CNN</code>, where the fonts of every glyph is determined. With the use of the <em>codebook</em>, this module translates
the determined fonts to a list of integers, which then gets converted to a binary representation.

The binary representation gets converted to a string using UTF-8 encoding in the <code>Decoder</code>. The result is the <em>secret text</em>.
</p>

<p> 
'TODO' Max Text prüfen
</p>
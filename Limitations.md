## Limitations from the FontCode paper
The FontCode paper addresses at the end some limitations of their work, that occurred to them during the evaluation process. We here set them into perspective to our achieved implementation.

<table>
<th>
FontCode
<td>NOGRAPHY</td>
</th>

<tr>
<td>
Just (preinstalled) standard fonts (like Times New Roman) used
</td>
<td>
We can choose any TrueType-Font and randomly perturb each glyph to generate a new codebook (as described in the chapter [Perturbed glyphs](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Perturbed-glyphs))
</td>
</tr>

<tr>
<td>
Large resolution and font size for extracting from rasterized text document (image)
</td>
<td>
During our evaluation progress we determined a minimal resolution of 300 dpi. Currently we use a font size of 72, a smaller one might be possible but optimizing towards small fonts wasn't tried. TODO: Robert Maybe we should try it? (without retraining the net).
</td>
</tr>

<tr>
<td>
Rely on standard OCR library to detect and correctly recognize all characters
</td>
<td>
We adapted the standard OCR library tesserocr for our OCR module to detect the glyphs consistently. This is done to reuse the numerous optimization on the OCR function, during the evaluation phase and character whitelisting only our allowed and used ones. TODO: Andreas nochmal Satz anschauen 
</td>
</tr>

<tr>
<td>
Cases like text that is completely occluded from the camera, contaminated by other inks, heavily crumpled on the paper, or attached to a highly curved surface 
</td>
<td>
This problem cannot be addressed due to how our implementation of the error correction scheme and the neural network detection of glyphs works. With a further improvement on the error correction and the detection of glyphs and other image content this could lead to a recovered <em>secret text</em> also from a missing letters text as well.
</td>
</tr>
</table>

## Limitations of our implementation
Here we describe in short the detected limitations of our implementation from the FontCode paper.
* The error correction can correct only up to two incorrect letters in one text block (usually just one). In some special cases the error correction fails, which we cannot explain yet. 
* The error correction also fails if one or more glyphs of the <em>dummy text</em> are not recognized as character at all. This leads to a block-shift in the codeword length which is currently impossible to recover from.
* The encoded image can not be printed out and then retrieved back via scanner/camera, because of the perturbation on the glyphs is not strong enough as discussed in the previous chapters.

'TODO' Adressing Limitations + Unterkapitel zu Fontcode / Doku failing cases (Robert, Andreas)

'TODO' turn this into a table
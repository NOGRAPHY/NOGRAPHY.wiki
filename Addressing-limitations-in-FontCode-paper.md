# Addressing limitations from FontCode paper
The FontCode paper addresses at the end some limitations of their work, that occured to them during the evaluation process. We here set them into perspective to our achieved implementation. 
* Just (preinstalled) standard fonts (like Times New Roman) used: 
  * We can choose any (open-source) font we like and randomly pertub min. three anker points of each glyph with a passion distribution to generate a new codebook (as discribed in the chaper 'Pertubed glyphs'). 
* Large resolution and font size for extracting from rasterized text document (image):
  * During our evaluation progress we determined a (min. 300 to 900 dpi, font size: 12) `TODO` Robert: Info dazu schreiben
* Rely on standard OCR library to detect and correctly recognize all characters:
  * We addapted the standard OCR libary tesserocr for our OCR module to detect only the glyphs consistently. This is done to numerous optimization on the OCR function, during the evaluation phase and character whitlisting only our allowed and used ones.  
* Cases like text the is completely occluded from the camera, contaminated by other inks, heavily crumpled on the paper, or attached to a highly curved surface  
  * This problem cannot be addressed due to how our implementation of the error correction scheme and the neural network detection of glpyhs works. With a further improvement on the error correction and the detection of glpyhs and other image content this could lead to a recovered <em>secret</em> also from a missing letters text as well.

# Addressing limitations our implementation
Here we describe in short the detected limitations of our implementation from the FontCode paper.
* The error correction can correct only up to two incorrect letters in one text block (usually just one). In some special cases the error correction fails, which we cannot explain yet. 
* The error correction also fails if one or more glyphs of the dummy are not recognized as character at all. This leads to a block-shift in the codeword length which is currently impossible to recover from.
* The encoded image couldn't be printed out and then retrieved back via scanner/camera, because of the perturbation on the glyphs isn't strong enough as discussed in the previous chapters.

'TODO' Adressing Limitations + Unterkapitel zu Fontcode / Doku failing cases (Robert, Andreas)
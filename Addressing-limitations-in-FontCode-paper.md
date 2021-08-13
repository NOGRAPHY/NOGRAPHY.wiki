* Just standard fonts (like Times New Roman): 
  * We can choose any we like and randomly pertub min. three anker points of each glyph with a passion distribution to generate a new codebook. 
* Large resolution and font size for extracting from rasterized text document (image):
  * Currently in evaluation progress (min. 300 to 900 dpi, font size: 12)
* Rely on OCR library to detect and correctly recognize all characters
  * With adaption of our OCR module detects the glyphs consistently now
* Cases like text the is completely occluded from the camera, contaminated by other inks, heavily crumpled on the paper, or attached to a highly curved surface cannot be addressed due to how the error correction scheme and the neural network detection works. With a further improvement of the error correction the scheme could be able to recover from missing letters in the text as well.

'TODO' Adressing Limitations + Unterkapitel zu Fontcode / Doku failing cases / print  (Robert, Andreas)
Our interpretation resulted in an implementation of a web-application to hide and later expose any <em>secret text</em> in an given <em>dummy text</em>. We now present in short our proposals for further improvement on the project.

* Our method currently works only with whitelisted characters and the English language. But in the future an adoption for other languages or symbols for like mathematical equations could be possible.
* Currently, our approach is not optimized for application speed, because of our system architecture. How to speed up the hiding and exposing process on the website is an interesting venue for future work.
* Further improvement on the error correction scheme and the detection of glyphs as well as other image content could lead to recovering _secret texts_ also from missing letter texts as well.
* With adoptions to the glyph perturbation, like greater changes to the anchor points printing on paper and retrieving the secret information back could be accomplished. This could be done using specified weights for each perturbed font. Another way could be leveraging font interpolation.
* At the moment we output our encoded message as text in an image. With some changes it would be possible to instead generate a PDF file. That would solve the compression problem which occurs on pixel-based images and corrupts our detection process. 

# ACKNOWLEDGMENTS
We are very grateful to thank [Prof. Dr. Barbara Staehle](https://www.htwg-konstanz.de/hochschule/fakultaeten/informatik/orga/professoren/staehleb/) for hosting this exciting team project and her constructive feedback during all work phases.
A special thank you also to creator of the [FontCode paper](https://www.cs.columbia.edu/cg/fontcode/) Chang Xiao, Cheng Zhan and Changxi Zheng  from the Columbia University for there extraordinary work in the field of text steganography and development of these new method to hide information in an unobtrusive yet machine-recognizable way.

'TODO' Jeder dem etwas einfällt
Brainstroming: Verbesserungen Embedder/Exposer (Spreading), Anwendungsmöglichkeit (Unterkapitel), Checksum um korrektheit der secret message zu erkennen
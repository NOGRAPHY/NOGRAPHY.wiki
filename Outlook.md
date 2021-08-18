Our interpretation resulted in an implementaiton of a web-application to hide and later expose any <em>secret message</em> in an given <em>dummy text</em>. We would now present in short our propses for further improvement on the project.

* Our method currently works on the allowed, whitelisted characters and the english language. But in the future an adoption for other languages or symbol for like mathematical equations should be possible.
* Currently, our approach is not optimized for application speed, because of our system architecture. How to speed up the hiding and exposing process on the website is an interesting venue for future work.
* Further improvement on the error correction scheme and the detection of glpyhs as well as other image content could lead to recovering secret's also from missing letter text's as well.
* With adoptions to the glyph pertubation like bigger changes to the three anker points or even interploation between a small and a big representation of the font a printing on paper and retrieving the secret information back could be accomplished. This could be done also using specificed weights for each perturbing fonts.
* At the moment we output our encoded message as text in an image. With some changes it would be possible to generated instead of this a PDF-file. Here we also have an solution to the compression problem which occures on pixel images and corrupes our detection process. 

# ACKNOWLEDGMENTS
We are very grateful to to thank Prof. Dr. Barbara Stähle for hosting this exciting team-project and her constructive feedback during all work phases.
A special thank you also to creator of the FontCode paper CHANG XIAO, CHENG ZHANG, and CHANGXI ZHENG from the Columbia University for there extraordinary work in the field of text steganography and development of these new method to hide information in an unobtrusive yet machine-recognizable way.

# todo
Use font weights for perturbing fonts.

'TODO' Jeder dem etwas einfällt
Brainstroming: Print, Verbesserungen Embedder/Exposer (Spreading), Font-Interpolation, andere Formatausgabemöglichkeiten, Anwendungsmöglichkeit (Unterkapitel), Geheimtexte nicht komprimiert versenden
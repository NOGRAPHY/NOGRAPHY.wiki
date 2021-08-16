In the first approach of the architecture we've shown, our system is capable of embedding a _secret text_ into a _dummy text_ using existing fonts.
However, to the keen eye it's clear, that the result is using different fonts for each letter. This could lead to suspicion, that this image might 
contain any form of further information. A less conspicuous solution would include fonts, which visually don't differ to the naked eye.

## FontCode

The [paper](https://arxiv.org/abs/1707.09418) this project is inspired by, is using the concept of _font manifold_ by [Campbell and Kautz](https://ndfcampbell.org/research/fonts/).
Here every location in the manifold represents a unique font, which appears to be visually similar to near neighbors in the manifold.

While this approach yields diverse and useful results, it also is very resource heavy. To reduce this, a naive approach was developed
to tackle the problem of generating perturbed fonts. 

## Structure of glyphs

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Perturbed%20glyphs/fontforge_glyph_n.png"/>
<br>
Figure 1. The glyph N of the font <a href="https://github.com/liberationfonts/liberation-fonts/releases/tag/2.1.4">Liberation Serif</a> displayed using <a href="https://fontforge.org/">FontForge</a>.
</p>

We narrow the support of fonts of our project to [TrueType Font](https://developer.apple.com/fonts/TrueType-Reference-Manual/) only.

The glyphs of the TrueType fonts are made out of straight lines segments and quadratic Bézier curves. Figure 1 shows the glyph with its lines and points.

## Perturbing glyphs









[comment]: <> (Instead of changing the font type to embed the secret message into the text the paper proposes a method to slightly perturb each glyph of the alphabet. So an human eye can't, but and computer learning algorithm can distinguish between them. To generate such perturbtation to existing font's we propose to train a so called variational autoencoder &#40;VAE&#41;. A VAE is made of two trained neural network with a [latent space]&#40;https://fontjoy.com/projector/&#41; in between. The first "encoder" network learn's from high dimensional input data &#40;like an image&#41; and brings it down to a bottleneck layer &#40;latent space&#41;. The "decoder" network then samples from the encoded input and converts this to back to the orginal size. )

[comment]: <> (![framework perceptual font manifold]&#40;https://ieeexplore.ieee.org/mediastore_new/IEEE/content/media/8938204/8949172/8949291/402100a041-fig-3-source-large.gif&#41;)

[comment]: <> ([Figure 1 from "Perceptual Font Manifold from Generative Model"]&#40;https://ieeexplore.ieee.org/document/8949291&#41;)

[comment]: <> (Via [interpolation in the latent space]&#40;https://colab.research.google.com/drive/1_3_HXNhasK5qZR3nvziMixiOvfPJKd4Z#scrollTo=oNg99iWJuAOP&#41; and learning of the most relevat features the resuts show images with a slightly different representation of the fonts. For 46 different leared fonts this looks like [this]&#40;http://vecg.cs.ucl.ac.uk/Projects/projects_fonts/projects_fonts.html#interactive_demo&#41;. For defining the best "sample glyph" from this manifold a "distance metric is proposed in the [fontcode paper]&#40;https://www.cs.columbia.edu/cg/fontcode/fontcode.pdf&#41;. )

'TODO' Ekrem schreiben/prüfen
This chapter addresses the first part of the implementation. To facilitate the development of the overall system, one essential point was initially omitted: perturbed glyphs.

The idea was not to manipulate individual text characters minimally, but to use different existing fonts for the codebook. One advantage of this is that no time had to be spent manipulating characters to develop the overall system. Another advantage is that CNN training is much easier. If it is already not possible to distinguish individual fonts, it makes no sense to minimally manipulate individual text characters. Thus, a system is first developed which can distinguish individual fonts.




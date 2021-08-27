## Introduction

To address the problem of transmission
errors [(Shannon 1948)](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) that can
occur over the process of embedding and retriving the _secret text_ from the image, we implemented the error correction
scheme presented in the [FontCode paper](https://arxiv.org/abs/1707.09418).

Common error correction schemes are based on the approach of dividing the _dummy text_ into blocks of specific length
(block coding). In our case a sequence of letters are divided into blocks with a length of 5 letters each. This number
is chosen to enable brute-force search of the minimal hamming distance between two codewords sufficient fast in the
decoding process later. Unfortunately the determined blocks are ill-suited for traditional block coding schemes like the
hamming codes. This is because every letter can have a different capacity for embedding integers according to the
codebook. Therefore, we need to find a prime power that is lower than the block size order to embed the codeword
integers (which can be noticeably smaller than the block size).

To address these challenges the paper presents a method based on the chinese remainder theorem - the so-called Chinese
Remainder Codes (CRC). The process divides the _dummy text_ into letter sequences (blocks) of size 5 each and embed one
integer (representation of a _secret text_ character) in this specific block. For it to work the _secret text_ must be
mapped into a series of integers first. Then a function can encode these into a vector of integers (codeword). This
function also ensures that every integer in codeword vector can be embedded correctly into the specified letter block.
Likewise, the encoding function must be injective, so a neural network determined codeword can be uniquely mapped back
to the corresponding integer representation through a decoding function. The actual decoding with error correction is
done using the minimal hamming distance between the detected codeword and all possibilities within the 8-Bit coding
range (256). These proceedings must be computed significantly fast in oder to encode and decode the secret in a timely
fashion.

In the following paragraphs we are going to explain the encoding and decoding steps furthermore in detail.

### Encoding process

To encode and decode a _secret text_ a module
called  <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L61"><code>
CRTCode</code></a> is developed. This class contains
an <a href=https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L150><code>
encoding</code></a> and
a <a href=https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L115><code>
decoding</code></a> functionality based on the chinese remainder theorem for the error correction.

At the first step
the <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L61"><code>
CRTCode</code></a> is initialized with all co-prime numbers below our codebook size of 8 (1, 2, 3, 5, 7). These values
are the encoding basis. To encode now the binary chunks from the
first <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Encoder"><code>Encoder</code></a> version we convert them into
integer representation and encode them
via <img src="https://render.githubusercontent.com/render/math?math=%5Ccolor%7BOrangeRed%7Dchunk_i\:mod\:basis_i" height="16">
to a codeword vector each, as shown below for the letter _A_.

**Chinese remainder code (CRC) encoding**

    character secret text: A
    binary representation: 0b1000001
    integer representation: 65

    encoding capacity (co-prime basis): [1, 2, 3, 5, 7]
    
    encoding 'A' to codeword:
    65 mod 1 is 0
    65 mod 2 is 1
    65 mod 3 is 2
    65 mod 5 is 0
    65 mod 7 is 2
    codeword (according to chinese remainder theorem): [0, 1, 2, 0, 2]

    encoded secret text: A -> 0b1000001 -> 65 -> [0, 1, 2, 0, 2]

These vectors are converted into binary representation, split into chunks the length of base 3 and then extend into one
list for the <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Embedder"><code>Embedder</code></a> module. An example
how its work is given below for the input string _Hello World_.

    Secret string: 'Hello World'
    Codeword vectors: 0, 0, 0, 2, 2,  0, 1, 2, 1, 3,  0, 0, 0, 3, 3,  0, 0, 0, 3, 3,  0, 1, 0, 1, 6,  0, 0, 2, 2, 4, 
                      0, 1, 0, 2, 3,  0, 1, 0, 1, 6,  0, 0, 0, 4, 2,  0, 0, 0, 3, 3,  0, 0, 1, 0, 2
    Binary encoding: '000', '000', '000', '010', '010',  '000', '001', '010', '001', '011',  '000', '000', '000', '011', '011',
                     '000', '000', '000', '011', '011',  '000', '001', '000', '001', '110',  '000', '000', '010', '010', '100', 
                     '000', '001', '000', '010', '011',  '000', '001', '000', '001', '110',  '000', '000', '000', '100', '010', 
                     '000', '000', '000', '011', '011',  '000', '000', '001', '000', '010'

### Decoding process

To decode the embedded <em>secret text</em>, some adoptions to the
first <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Decoder"><code>Decoder</code></a> version must be done as well.

First we check if the length of detected font indexes from the neural network is lower than five times _secret text_.
The error correction would fail in that chase, so we raise an error (discussed further in chapter limitations - now fixed by removing these ["uncomplete" block](https://github.com/NOGRAPHY/NOGRAPHY/blob/3eb26361de988391ce303e133b1b9d373040bf28/expose/app/decoder/decoder.py#L11).
Following we initialize again
a <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L61"><code>
CRTCode Object</code></a> with all co-prime numbers below our codebook size of 8 (1, 2, 3, 5, 7) for the
correct decoding. For the decoding of the given binary representation detected by the neural network we iterate through
the list and select at each iteration a subset of 5 values (equivalent to one block). This block is then converted into
its integer representation. After clearing the current codeword values, to avoid unwanted occurring errors, we then write these values as new codeword into
the <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L61"><code>
CRTCode Object</code></a>.

In the next step, an
empty <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/0896cec9a733b9218517bad4f8071d9d4be033cb/error_correction/CRC.py#L244"><code>
Message Class Object</code></a> is created. It is then filled with the current codeword decoded to the minimal hamming
distance between all possibilities (range - as mentioned in the introduction). This process is done iterative for all
detected blocks, until we get the correct string representation back. In this example you can see the successfully
recovered _secret text_ from the encoding process above.

    CNN detected binary representation: '000', '000', '000', '010', '010',  '000', '001', '010', '001', '011',  '000', '000', '000', '011', '011',
                                        '000', '000', '000', '011', '011',  '000', '001', '000', '001', '110',  '000', '000', '010', '010', '100', 
                                        '000', '001', '000', '010', '011',  '000', '001', '000', '001', '110',  '000', '000', '000', '100', '010', 
                                        '000', '000', '000', '011', '011',  '000', '000', '001', '000', '010'
    converted integer representation:   0, 0, 0, 2, 2,  0, 1, 2, 1, 3,  0, 0, 0, 3, 3,
                                        0, 0, 0, 3, 3,  0, 1, 0, 1, 6,  0, 0, 2, 2, 4,
                                        0, 1, 0, 2, 3,  0, 1, 0, 1, 6,  0, 0, 0, 4, 2,
                                        0, 0, 0, 3, 3,  0, 0, 1, 0, 2
    Decoded secret with error(s): 'Hello World'

Now even if one transmission error in an _secret text_ block occurred, we can successfully recover this letter as shown
below. In some special cases our error correction scheme is also able to correct up to two codeword mistakes.

**Chinese remainder code (CRC) decoding with error correction example for letter A**

    decoded secret text: A <- 0b1000001 <- 65 <- [0, 1, 2, 0, 2]

    codeword with transition error on first index: [0, 1, 2, 0, 2] -> [-2, 1, 2, 0, 2]
    error decode message: A <- 0b1000001 <- 65 <- [-2, 1, 2, 0, 2]

### Improved Error Correction Capability

To improve the error correction capability furthermore, the paper refers to a concept of maximum likelihood decoding. We
are skipping this concept, because this implementation requires the use of the "distance" function (mentioned in paper)
to determine the "nearest" glyph on the font manifold. Since we choose to use random perturbed pixels for each glyph we
did not have these function available. Moreover, we did not expect many transmission errors, because our implementation
only works on digital generated content (not on printed/scanning like in the paper), where error most likely occur from
false neural network classification.
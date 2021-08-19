## Introduction

To address the problem of transmission errors (coding theory for noise channels [Shannon 1948]) that can occur over the process of embedding and retriving the secret message from the image, we implemented the error correction scheme presented in the paper.

Common error correction schemes are based on the approach of deviding the message into blocks of specific length (block coding). In our case a sequence of letters are divided into block's with a length of 5 (k) letters each. This number is chosen to enable brute-force search of the minimal hamming distance between two codewords suffcient fast later in the decoding process. Unfortunately the determined blocks are ill-suited for traditional block coding schemes like the hamming codes. This is because every letter has a different capacity for embedding integers and we need to find a prime power that is lower than the block size order to embed the integers (which can be noticeably smaller than the block size).

To address these challenges the paper presents a method based on the chinese remainder theorem - the Chinese Remainder Codes (CRC). 
The process is to divide a text into letter sequences (blocks) of size 5 each and embed an integer (represenation of a secret letter) in this block.
Therefor the secret message must be mapped into a series of integers first. Then the encoding function phi is a vector of integers (codeword).
These function ensures that every integer in codeword can be embedded in the speficifed letter block.
Likewise it must be injective, so an codeword can be uniquely mapped to the corresponding integer representation through a decoding function. Then the decoding is done using the minimal hamming distance function between two codewords.
These procieedings are computing significantly fast in oder to encode and decode the secret in a timely fashion. 

In these following paragraphs we are going to explain the encoding and decoding steps furthermore in detail.
### Encoding process 
For the encoding process the <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Encoder"><code>Encoder</code></a> module is adopted. The first part of converting the string into its UTF-8 binary representation and split and reverse them into chunks the length of base 8 is identical. Next we initialize an <code>CRTCode Object</code> with all co-prime numbers below our codebook size. This class contains the functionality for encoding and decoding our used for error correction method. To now encode the previously create bit chunks we interate over these and generate 
the corresponding codeword according to the chinese reaminder theorem. These codewords are then splited again into chunks the length of 3 and converted to it's integer representation for the <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Embedder"><code>Embedder</code></a>. At the end we have a list of integers, in which each five blocks represents one encoded <em>secret letter</em>.

    Secret string: 'Hello World'
    Binary encoding:'000', '000', '000', '010', '010',  '000', '001', '010', '001', '011',  '000', '000', '000', '011', '011',
                    '000', '000', '000', '011', '011',  '000', '001', '000', '001', '110',  '000', '000', '010', '010', '100', 
                    '000', '001', '000', '010', '011',  '000', '001', '000', '001', '110',  '000', '000', '000', '100', '010', 
                    '000', '000', '000', '011', '011',  '000', '000', '001', '000', '010'
    Binary to integer encoding: 0, 0, 0, 2, 2,  0, 1, 2, 1, 3,  0, 0, 0, 3, 3,  0, 0, 0, 3, 3,  0, 1, 0, 1, 6,  0, 0, 2, 2, 4, 
                                0, 1, 0, 2, 3,  0, 1, 0, 1, 6,  0, 0, 0, 4, 2,  0, 0, 0, 3, 3,  0, 0, 1, 0, 2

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
    codeword (according to chinese remainder theorem): [0, 2, 2, 0, 2]

    encoded secret text: A -> 0b1000001 -> 65 -> [0, 2, 2, 0, 2]

### Decoding process
To decode now the the embedded <em>secret</em> there must be some adoptions to the <a href="https://github.com/NOGRAPHY/NOGRAPHY/wiki/Decoder"><code>Decoder</code></a> as well. First if the length of font indexes is lower than five times secret message it raises an error. In the next step a <code>CRTCode Object</code> with all previous determined co-prime numbers is initialize again. For the decoding of the bineary representation detected by the CNN we iterate through the given list and select a sub-list of 5 (each block). We transform these values to it's integer representation and clear codeword of the actual <code>CRTCode Object</code> to avoid possible errors. With the decoding to previous correct set basis for every block we get the string representation back.

    CNN detected binary representation: '000', '000', '000', '010', '010',  '000', '001', '010', '001', '011',  '000', '000', '000', '011', '011',
                                        '000', '000', '000', '011', '011',  '000', '001', '000', '001', '110',  '000', '000', '010', '010', '100', 
                                        '000', '001', '000', '010', '011',  '000', '001', '000', '001', '110',  '000', '000', '000', '100', '010', 
                                        '000', '000', '000', '011', '011',  '000', '000', '001', '000', '010'
    Decoded secret with error(s): Hello World

**Chinese remainder code (CRC) decoding with error correction example for letter A**

    decoded secret text: A <- 0b1000001 <- 65 <- [0, 2, 2, 0, 2]

    codeword with transition error on first index: [0, 1, 2, 0, 2] -> [-2, 1, 2, 0, 2]
    error decode message: A <- 0b1000001 <- 65 <- [-2, 1, 2, 0, 2]

### Improved Error Correction Capability
To improve the error correction capability furthermore, the paper refers to a concept of maximum likelihood decoding. We are skipping this concept, because for this implementation the use of the "distance" function to determine the "nearest" glyph on the font manifold is needed. Since we choose to use random perturbed pixels of each glyph we didn't have these function. Furthermore we didn't expect as many transmission errors, because our implementation only works on digital generated content (not on printed/scanning like in the paper).   

'TODO' Andreas & Mats schreiben
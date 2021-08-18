The <code>Encoder</code> is responsible to convert the <em>secret text</em> to it's binary representation.
To illustrate the functionality, we'll demonstrate it using the following string.

    string:                 Hello World
    binary representation:  01001000 01100101 01101100 01101100 01101111 00100000 01010111 01101111 01110010 01101100 01100100

This figure shows the UTF-8 binary representation of the string <code>"Hello World"</code>.

To understand how the <code>Encoder</code> works, we'll need to look into the <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5"><em>codebook</em></a> as well.
It maps an index to an already existing font, with it's name and an optionally chosen color representation. The <code>Embedder</code> will then take the binary representation and use the <em>codebook</em>-mapping to embed a binary integer into the <em>dummy text</em>.

The binary representation of the string <code>"Hello World"</code> shown above needs to be split into chunks, so that every chunk of a binary number can get embedded into a single glyph of the <em>dummy text</em>.
The size of every chunk is derived from the number of entries in the <em>codebook</em>. The <code>Embedder</code>, using a <em>codebook</em> with ![n](https://render.githubusercontent.com/render/math?math=%5Ccolor%7Bred%7Dn) entries,
is capable of embedding binary representation of integers with ![floor(log2(n))](https://render.githubusercontent.com/render/math?math=%5Ccolor%7Bred%7D%20%5Clfloor%20%5Clog%20_%7B2%7D(n)%20%5Crfloor) digits into a single glyph. Our implemented <a href="https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5"><em>codebook</em></a> has 8 entries, which leads to a binary chunk size of 3.

In conclusion, the <code>Encoder</code> converts a given string, to it's UTF-8 binary representation, and splits them into chunks, with the size determined by the number of entries in the given <em>codebook</em>. This result of this process is shown in the figure below.

    string:                 Hello World
    binary representation:  01001000 01100101 01101100 01101100 01101111 00100000 01010111 01101111 01110010 01101100 01100100
    chunks:                 000 100 100 001 100 101 011 011 000 110 110 001 101 111 001 000 000 101 011 101 101 111 011 100 100 110 110 001 100 100

First the algorithm reverses the binary representation, because otherwise this would lead to a remainder in our case. For example hear splitting a binary number with the length of eight by chunks of size three, would lead to a remainder of 2.
By reversing the binary representation, the remainder can be filled up with zeros, without changing the initial binary value.

After reversing the binary number, in the second step the binary's are splited into the chunks, by the <em>codebook</em> entries given chunk size. If needed, zeros are appended at the beginning of the chuck to maintain the specificed chunk size.
After that the string is reversed once again, to get it back to it's original order.
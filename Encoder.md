The <code>Encoder</code> is responsible to convert the <em>secret text</em> to its binary representation.
To illustrate the functionality, we'll demonstrate it using the following string.

    string:                 Hello World
    binary representation:  01001000 01100101 01101100 01101100 01101111 00100000 01010111 01101111 01110010 01101100 01100100

This figure shows the UTF-8 binary representation of the string <code>"Hello World"</code>.

### Existing Fonts

Here we'll discuss the functionality, where we rely on already existing fonts in the <em>codebook</em>.

To understand how the <code>Encoder</code> works, we'll need to look into the <a href="https://github.com/steganographie-HTWG/steganographie/blob/7beabbf0527fbb1fce36f034619808f17a3fbce0/embedder/embedder.py#L5"><em>codebook</em></a> as well.
It maps an index to an already existing font, with its name and optionally a chosen color. The <code>Embedder</code> will take the binary representation and use the <em>codebook</em>-mapping to embed a binary integer into the <em>dummy text</em>.

The binary representation shown above needs to be split into chunks, so every chunk of a binary number can get embedded into a glyph of the <em>dummy text</em>.
The size of every chunk is related to the number of entries in the <em>codebook</em>. The <code>Embedder</code>, using a <em>codebook</em> with ![n](https://render.githubusercontent.com/render/math?math=%5Ccolor%7Bblue%7Dn) entries,
is capable of embedding binary integers with ![floor(log2(n))](https://render.githubusercontent.com/render/math?math=%5Ccolor%7Bblue%7D%20%5Clfloor%20%5Clog%20_%7B2%7D(n)%20%5Crfloor) digits into a single glyph.

Our implemented <a href="https://github.com/steganographie-HTWG/steganographie/blob/7beabbf0527fbb1fce36f034619808f17a3fbce0/embedder/embedder.py#L5"><em>codebook</em></a> has 8 entries, which leads to a chunk size of 3.

In conclusion, the <code>Encoder</code> converts a given string, to its UTF-8 binary representation, and splits it into chunks, with the size determined by the number of entries in the <em>codebook</em>.

    string:                 Hello World
    binary representation:  01001000 01100101 01101100 01101100 01101111 00100000 01010111 01101111 01110010 01101100 01100100
    chunks:                 000 100 100 001 100 101 011 011 000 110 110 001 101 111 001 000 000 101 011 101 101 111 011 100 100 110 110 001 100 100

First the algorithm reverses the binary representation, because for example splitting a binary number with the length of ten by chunks of size three, would lead to a remainder.
By reversing the binary representation, the remainder can be filled up with zeros, without changing the initial binary value.

After reversing the binary number, it splits it into the chunks, by the given chunk size. If needed, it appends zeros at the front to maintain the chunk size.
After that it reverses the string once again, to get it in its original order.
After achieving the aforementioned, NOGRAPHY was pushed to a level that we consider a breakthrough.

The implementation of this state was released under the version [v0.1](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1). 

A summary of things NOGRAPHY is capable of doing now:
- Encode a secret text to its binary representation
- Embed that secret in a dummy text, represented as different fonts
- Create a PDF and PNG as a result
- Recognize the fonts with a CNN
- Reverse the encoding
- Expose the secret

Since this is what we had identified as core of the problem, we were now able to progress further into several directions, which the next chapter exhibits in detail.

For the further development we decided to narrow down the accepted characters inside the _dummy text_ to the first 128 ASCII-characters only. 
This stems from the [OCR](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Optical-Character-Recognition-(OCR)) having problems identifying the glyphs correctly, when having non ASCII-characters (as in `ä`, `ø`, `ß` etc.).
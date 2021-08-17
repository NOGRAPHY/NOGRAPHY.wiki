Welcome to the NOGRAPHY wiki!

In this wiki you can read about our decisions, the problems we encounterd and our solutions. If you just want to use NOGRAPHY, check out our [readme](https://github.com/NOGRAPHY/NOGRAPHY).

NOGRAPHY is an information embedding technique. It makes it possible to hide user-specific secrets in a presented dummy text. This is done by selectively disturbing text characters. Thus, a png image is generated that contains a secret in the form of modified text characters that are not visible to the human eye. Only a trained CNN is able to recognize the disturbed text characters and decode them using a codebook. In addition, an error correction was implemented, which makes the overall system work more reliably. 

NOGRAPHY is heavily inspired by [FontCode](https://www.cs.columbia.edu/cg/fontcode/), a project that also hide information in tweaked characters in a dummy text. This project attempts to re-implement the existing system through the available paper of FontCode.

If you want to use our NOGRAPHY implementation, click [here] (https://www.nography.cc/). To begin, you have to type in your secret in the top text box. Then you have to think of a dummy text, which will be revealed later. If you now press "Hide secret in image", a png image is generated, which can then be downloaded. To decode the secret message, simply press the "Expose secret from image" button and then upload the previously created image. After a few seconds, the secret will be displayed on the website.

Erklärung Inhaltsverzeichnis (Timeline) 
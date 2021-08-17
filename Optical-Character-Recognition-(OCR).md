Optical character regocnition is the conversation of images of characters into machine-encoded text. We use OCR to convert images of texts with hidden messages to machine-encocded text. We also determine the characters and create a seperate image for each character. Those images are then processed by our CNN. To archive this we use [tesseract](https://github.com/tesseract-ocr/tesseract). Tesseract is an OCR-engige and is currently developed by Google. It provides a variety of functions and methods to detect text in images.  
At the beginning we were using [pytesseract](https://pypi.org/project/pytesseract/) for our character regognition. Pytesseract is a wrapper for tesseract and as the name states it is used in python. Our first steps looked promising as we were able to able to extract the correct letters of a text reliably. The creation of seperate images for each letter requires to find the correct position of this character. This is also possible with pytesseract but somehow there were a few errors from time to time.  

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/ocr/pytesseract_error.png">
<br>
Figure 1. First OCR attempt
</p>

We were not able to determine the correct positions for all letters so the creation of single pngs would create unusable pictures. After some time we decided that we should look after an alternative to pytesseract. We found [tesserocr](https://github.com/sirfz/tesserocr).  
Tesserocr is also a wrapper for tesseract but its functions are more convenient and we didnt ran in the same problems. After some tinkering we were able to create the following picture.  

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/ocr/tesserocr_result.png">
<br>
Figure 2. Second OCR attempt
</p>

Here every character gets recognized correctly and the positions of the boxes is are also correct. If this step didnt't throw an error, we iterate over the boxes and only process symbols, which our whitelist contains. By default the whitelist only contains A-Z and a-z. So all other symbols are ignored.  
<p align = "center">
<img src ="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/ocr/OCR_whitelist_example.png">
<br>
Figure 3. Boxes with whitelsit
</p>
In the next step we iterated over the coordiantes of those boxes and extracted every character as single png. At last we resize and scale every image so that they can be processed more easily. Those images are then used as input for our CNN in the next step.

'TODO' Mats dann Ekrem Text prüfen
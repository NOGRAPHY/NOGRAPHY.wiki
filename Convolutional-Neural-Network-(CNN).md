A Convolutional Neural Network (CNN) is a topic of artificial neural networks and are widely used in image recognition. They distinguish themselves by using convolutional layers.
The neurons in the first layer are not connected to every single pixel of the input image. They are only connected to their receptive fields.
Each neuron of the second convolutional layer is connected only to neurons of the receptive field of the previous layer. In this way the architecture 
is able to concentrate on small low-level features in the layer, collect them larger high-level features and pass them on into the next layer, and so on.

The CNN in this application needs to be able to distinguish the font of images of different glyphs.
A decision was made to develop two different CNNs and later on decide which will be used for the further steps.

The first concept is a _model per glyph_, where each specific ASCII-character gets its own CNN.
Meaning a single model can only distinguish the font of the same ASCII-character.
In this concept the application must know the ASCII-character of the displayed letter, before it can pass it to the CNN.

The second concept is one _single model_, where one single CNN.
Meaning there doesn't need to be any knowledge, which letter the image displays. The model, will take any glyph image and will try to determine its font.

## Model per glyph
This module version uses a trained CNN model per glyph. It takes a glyph images and predicts as outcome the corresponding font arccording to the [codebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5). 
Our first type of version exploits the format-specific features (FSF) method. For example, specifically for Microsoft Word document, [Bhaya et al. [2013]](http://dx.doi.org/10.1146/annurev-genet-110410-132430)
assign each text character a different but visually similar font available in Word to conceal messages. We do this for 8 open-source available fonts in Latex, although keeping in mind that those changes are generally noticeable.
Later we propose a method to embed messages via structural perturbations (SP) to provides fine granularity coding by embedding information in individual letters, and thereby having a much larger information capacity.

### Dataset
The dataset used for the training process is located in [this directory](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/model_per_glyph/images). It is structured into directories for lower- and upper-case
images of glyphes from (a-z & öäü, A-Z & ÖÄÜ). These images where created using this [ocr module](https://github.com/NOGRAPHY/NOGRAPHY/blob/traindata_with_ocr/font_trainingsdata_generator/extract_with_ocr.py) in resolution of 300 dpi and 900 dpi.

### Preprocessing of Dataset:
Because of the small dataset size image augmentation is suggested for the training process. By using the [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and
[imgaug](https://github.com/aleju/imgaug) the glyph images are randomly augmented with the following augmentations during the training process:

* Gaussian blur whose standard deviation is uniformly distributed between 0 (no blur) and 3px
* Gaussian noise with zero mean and standard deviation 3

### CNN Architecture:
The network is designed according to the [paper](https://www.cs.columbia.edu/cg/fontcode/fontcode.pdf). Its structure is based of a first convolutional neural network containing 3 convolutional layers with following
max-pooling of 2x2 and a second fully connected neural network with 2 layers. For optimization purposes each layer contains a following normalization and a dopout layer. In the first layer the kernel size is set to 7 instead of 8. 

**Convolution Neural Network**
* Convolution Layer 1 (7×7×32)
* Convolution Layer 2 (5×5×64)
* Convolution Layer 3 (3×3×32)

**Fully Connected Neural Network**
* Fully Connected Layer 1 (128 neurons)
* Fully Connected Layer 2 (9 neurons)

<p style="text-align:center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/v0.1/cnn/model_per_glyph/net2vis/graph.svg">
<br>
Figure 1. 'TODO': add caption.
</p>

<p style="text-align:center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/v0.1/cnn/model_per_glyph/net2vis/legend.svg">
<br>
Figure 2. 'TODO': add caption.
</p>

### Framework (Keras):
As framework for the training and evaluation is keras used because of ist simplicity and variability. 

### Method
We currently train our network in Google Colab with the iPython notebook [font_recognition_cnn.ipynb](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb).
1. If not you need to create a [Google Account](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp) first and register to [Google Colab](https://colab.research.google.com/notebook)
2. Then open the [iPython notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb) in Google Colab
3. Import [font image folder](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/model_per_glyph/images) from Github or copy it to your Google Drive (change in code as you like)
4. Run notebook [font_recognition_cnn.ipynb](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb) in Google Colab



## Single model

### Glyph recognition

This module uses a CNN model and takes a list of glyph images and predicts their fonts and their representation in the [codebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5).

### Training regimen
This [iPython notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/single_model/training_regimen/train_cnn_single_model.ipynb) was used on [Google Colaboratory](https://colab.research.google.com/notebook) to train the model.

The basic structure of the used trainingdata is in [this directory](cnn/single_model/training_regimen/ocr_fonts). Used data was generated using [this script](https://github.com/NOGRAPHY/NOGRAPHY/blob/traindata_with_ocr/font_trainingsdata_generator/extract_with_ocr.py).
Images of glyphs (a-z & öäü, A-Z & ÖÄÜ) of each font used in the [codebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5) were extracted using OCR in resolution of 300dpi and 900dpi.

By using [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and [imgaug](https://github.com/aleju/imgaug) the glyph images are randomly augmented while training the model.


## Conclusion

'TODO' Andreas & Ekrem Text prüfen

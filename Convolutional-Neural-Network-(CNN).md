A Convolutional Neural Network (CNN) is a topic of artificial neural networks and is widely used in image recognition. It distinguishes itself by using convolutional layers.
The neurons in the first layer are not connected to every single pixel of the input image. They are only connected to their receptive fields.
Each neuron of the following convolutional layer is connected only to neurons of the receptive field of the previous layer. In this way the architecture 
is able to concentrate on small low-level features in the layer, collect them into larger high-level features and pass them on into the next layer, and so on.

The CNN in this application needs to be able to distinguish the font in images of different glyphs.
A decision was made to develop two different CNNs and later on decide which will be used for the further steps.

The first concept is a _model per glyph_, where each specific ASCII-character gets its own CNN.
Meaning a single model can only distinguish the font of the same ASCII-character.
In this concept the application must know the ASCII-character of the displayed letter, before it can pass it to the corresponding CNN.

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

### Preprocessing of the dataset
Because of the small dataset size image augmentation is suggested for the training process. By using the [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and
[imgaug](https://github.com/aleju/imgaug) the glyph images are randomly augmented with the following augmentations during the training process:

* Gaussian blur whose standard deviation is uniformly distributed between 0 (no blur) and 3px.
* Gaussian noise with zero mean and standard deviation 3.
<p align="center">
<img src="https://github.com/NOGRAPHY/NOGRAPHY/blob/master/doc/wiki/CNN/existing_fonts/model_per_glyph/single_model_glyph_aug.png"  width="400">
<br>
Figure 1. Augmentation of images during training preprocess.
</p>

### Model architecture
The network is designed according to the [paper](https://arxiv.org/abs/1707.09418). Its structure is based of a first convolutional neural network containing 3 convolutional layers with following
max-pooling of 2x2 and a second fully connected neural network with 2 layers. For optimization purposes each layer contains a following normalization and a dropout layer. In the first layer the kernel size is set to 7 instead of 8. 

**Convolution Neural Network**
* Convolution Layer 1 (7×7×32)
* Convolution Layer 2 (5×5×64)
* Convolution Layer 3 (3×3×32)

**Fully Connected Neural Network**
* Fully Connected Layer 1 (128 neurons)
* Fully Connected Layer 2 (9 neurons)

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/bccfd7bc69f63559855cc14ed69ef68d1f5ab8a2/cnn/model_per_glyph/net2vis/graph.svg">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/bccfd7bc69f63559855cc14ed69ef68d1f5ab8a2/cnn/model_per_glyph/net2vis/legend.svg">
<br>
Figure 2. Visualisation of the implemented <em>model per glyph</em> approach. Graph was generated using <a href="https://arxiv.org/abs/1902.04394">Net2Vis</a>.
</p>

### Training regimen
As framework for the training and evaluation is keras used because of ist simplicity and variability.

For the network training the training data from [this directory](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/model_per_glyph/images) was used, as discribed in detail in the Dataset paragraph above.

These images were preprocessed (randomly augmented) during the training process using the [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and [imgaug](https://github.com/aleju/imgaug) mentioned before (shown in figure 1).
The 
In the next figure the confusion matrix for the letter 'A' is exemplary shown. The ratio from correctly predicted to real glyphs lies hear by 500/500 or 100%.
<p align="center">
<img src="https://github.com/NOGRAPHY/NOGRAPHY/blob/master/doc/wiki/CNN/existing_fonts/model_per_glyph/single_model_glyph_cm.png?raw=true"  width="600">
<br>
Figure 3. Confusion matrix of the letter 'A' evaluated on randomly augmented glyphs.
</p>

The trained model was evaluated using further randomly generated glyphs of size 500 using the ImageDataGenerator.  The whole evaluation can be found in the section 'Model evaluation' in the [notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb).

**To comprehend the training process follow these steps:**

We currently train our network in Google Colab with the iPython notebook [font_recognition_cnn.ipynb](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb).
1. If not you need to create a [Google Account](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSign&flowEntry=SignUp) first and register to [Google Colab](https://colab.research.google.com/notebook)
2. Then open the [iPython notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb) in Google Colab
3. Import [font image folder](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/model_per_glyph/images) from Github or copy it to your Google Drive (change in code as you like)
4. Run notebook [font_recognition_cnn.ipynb](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/model_per_glyph/font_recognition_cnn.ipynb) in Google Colab

## Single model

### Dataset
The same dataset from the _model per glyph_ was used for this approach. An excerpt of this dataset can be found [here](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/single_model/training_regimen/ocr_fonts).

### Preprocessing of the dataset
Similarly to the first approach, the dataset needs to be augmented to counter the small size of the dataset.
The used augmentations can be found [here](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/single_model/training_regimen/train_cnn_single_model.ipynb) under the chapter 'Augmentation'.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/existing_fonts/single_model/augmented_training_data.png" width="250">
<br>
Figure 4. Excerpt of the augmented training data.
</p>

The augmentation takes places at stochastically random times, by applying Gaussian Blur and adding Gaussian Noise. By randomly resizing and resizing it back to the initial size, the images get even more disfigured.

### Model architecture
The architecture here is the same as in the [paper](https://arxiv.org/abs/1707.09418). The method `create_fontcode_model()` defines the CNN architecture in the [code](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/single_model/training_regimen/train_cnn_single_model.ipynb).
However rather than having 12 output-neurons, this model only has 9. This is because we have 8 different fonts in the [codebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5) and one default font, which doesn't contain any embedded information.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/existing_fonts/single_model/single_model_graph.png" width="600">
<br>
Figure 5. Visualisation of the implemented <em>single model</em> approach. Graph was generated using <a href="https://arxiv.org/abs/1902.04394">Net2Vis</a>.
</p>

### Training regimen
This [iPython notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/single_model/training_regimen/train_cnn_single_model.ipynb) was used on [Google Colaboratory](https://colab.research.google.com/notebook) to train the model.
By using the support of a GPU, the training of the model was enhanced by its speed.

The basic structure of the used trainingdata is in [this directory](https://github.com/NOGRAPHY/NOGRAPHY/tree/v0.1/cnn/single_model/training_regimen/ocr_fonts). Used data was generated using [this script](https://github.com/NOGRAPHY/NOGRAPHY/blob/traindata_with_ocr/font_trainingsdata_generator/extract_with_ocr.py).
Images of glyphs (a-z & öäü, A-Z & ÖÄÜ) of each font used in the [codebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/embedder/embedder.py#L5) were extracted using OCR in resolution of 300dpi and 900dpi.

By using [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and [imgaug](https://github.com/aleju/imgaug) the glyph images are randomly augmented while training the model.

The model was trained 100 epochs using [Adam](https://keras.io/api/optimizers/adam/) as the optimizer and [CategoricalCrossentropy](https://keras.io/api/losses/probabilistic_losses/#categoricalcrossentropy-class) as the loss function.
Training the model took about 7 minutes.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/existing_fonts/single_model/confusion_matrix.png">
<br>
Figure 6. Resulting confusion matrix of the trained model evaluated on randomly generated glyphs.
</p>

The trained model was evaluated using further randomly generated glyphs of size 500 using the ImageDataGenerator. The ratio of correctly predicted glyphs of the evaluation amounts to 498/500 or 99.6%.
This can be found in the section 'Model evaluation' in [notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/v0.1/cnn/single_model/training_regimen/train_cnn_single_model.ipynb).

Figure 6 is showing the confusion matrix of this evaluation process, by showing the true and predicted labels of the single glyphs. A diagonal 'line' similar to an identity matrix would depict a perfect outcome.

## Conclusion

To continue the development of the project, we settled on the _single model_ approach. While the _model per glyph_ would not only need to train a model for every glyph,
the [`Exposing`](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Exposing) module would always need to recognize the displaying ASCII-character of the glyph, to pass it to the CNN.
All models would need to be loaded, which would lead to rather big memory consumption.

By having only one single CNN model, the _single model_ approach solves these problems. Furthermore, there is no need of having any knowledge of the ASCII-character of the input glyph.
By training and evaluating the performance of this approach was proved. 
As in the first architecture, here we need to develop a CNN to recognize the fonts of the glyphs, too.
However here the glyphs are not distinctly dissimilar fonts, in this architecture the glyphs are slightly
perturbed, as discussed in the earlier [chapter](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Perturbed-glyphs).

The process of engineering a model, is similar as in the [chapter](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Convolutional-Neural-Network-(CNN)), where already existing fonts were used.

### Dataset
The dataset derives from the tool [`glyph_perturber.py`](https://github.com/NOGRAPHY/NOGRAPHY/tree/master/glyph_perturber). All the training data are images of the glyphs a-z & A-Z.

### Preprocessing of the dataset
Again we use the capabilities of [ImageDataGenerator](https://www.tensorflow.org/api_docs/python/tf/keras/preprocessing/image/ImageDataGenerator) and [imgaug](https://github.com/aleju/imgaug) to augment the dataset and to counter the small dataset size.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/pertubed_glphys/augmented_training_data.png" width="250">
<br>
Figure 1. Excerpt of the augmented training data.
</p>

Figure 1 displays the perturbed glyphs with randomly applied augmentations. The same type of augmentations are used in this procedure.
They are listed in the section 'Augmentation' in the [notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/master/expose/app/cnn/training_regimen/train_glyph_recognizer.ipynb).

### Model architecture
When attempting to design this CNN, the same model architecture of the previous [_single model_](https://github.com/NOGRAPHY/NOGRAPHY/wiki/Convolutional-Neural-Network-(CNN)#model-architecture-1)
was used. However, when training the model, the CNN was not able to converge to an adequate solution. An assumption was formed, that the
nuanced changes of the glyphs were too subtle for the previous architecture.

Therefore, a new architecture was designed for this new dataset. The architecture stems from the course "[Learn TensorFlow and deep learning, without a Ph.D.](https://cloud.google.com/blog/products/ai-machine-learning/learn-tensorflow-and-deep-learning-without-a-phd)" by [Martin Görner](https://twitter.com/martin_gorner).
The repository can be found [here](https://github.com/GoogleCloudPlatform/tensorflow-without-a-phd/tree/master/tensorflow-mnist-tutorial).
The course shows how to design and train a neural network to distinguish the [MNIST database](https://en.wikipedia.org/wiki/MNIST_database), which contains handwritten digits.
This use case is quite similar to ours, so it seemed adequate for this project.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/pertubed_glphys/model_graph.png" width="600">
<br>
Figure 2. Visualisation of the implemented model. Graph was generated using <a href="https://arxiv.org/abs/1902.04394">Net2Vis</a>.
</p>

Figure 2 shows a visual representation of the implemented model. In the [notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/master/expose/app/cnn/training_regimen/train_glyph_recognizer.ipynb) 
it can be found as the function `create_mnist_model`. 

Beside the differences of the Convolutional Layers, the Dense Layer has much more units, meaning it has more parameters to modify.

### Training regimen
This [iPython notebook](https://github.com/NOGRAPHY/NOGRAPHY/blob/master/expose/app/cnn/training_regimen/train_glyph_recognizer.ipynb) was used on on [Google Colaboratory](https://colab.research.google.com/notebook) to train the model.
Because the [`glyph_perturber.py`](https://github.com/NOGRAPHY/NOGRAPHY/tree/master/glyph_perturber) exports the training data into the expected directory structure, the workload can be reduced on the training side.
The used training data can be found [here](https://github.com/NOGRAPHY/NOGRAPHY/tree/master/expose/app/cnn/training_regimen/perturbed_pillow_fonts). This directory first needs to be uploaded to Google Drive.
The section 'Trainingsdata preperation' imports those files from Google Drive into the running [Jupyter Notebook](https://jupyter.org/) environment.

The model was trained 500 epochs using [Adam](https://keras.io/api/optimizers/adam/) as the optimizer and [CategoricalCrossentropy](https://keras.io/api/losses/probabilistic_losses/#categoricalcrossentropy-class) as the loss function.
Training the model took about 35 minutes.

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/CNN/pertubed_glphys/confusion_matrix.png">
<br>
Figure 3. Resulting confusion matrix of the trained model evaluated on randomly generated perturbed glyphs.
</p>

Figure 3 shows the confusion matrix, which was generated using 500 randomly generated perturbed glyphs.
The ratio of correctly calculated glyphs amounts 494/500 or 98.8%.

The resulting model gets saved in a [`.h5`-format](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) on the Google Drive,
which is then available for download.

### Wrapper & predicting
For predicting the glyph images, a wrapper was written in Python, which can be found [here](https://github.com/NOGRAPHY/NOGRAPHY/blob/master/expose/app/cnn/glyph_recognizer.py).
It basically is a class, which loads the trained model in `.h5`-format and offers a `predict(...)` method. By passing it the images in form of arrays of integers, it returns a prediction for every glyph.
## UGA CSCI 8360 - Data Science Practicum
## Project 3 - Neuron Finding

This project has been done as a Part of CSCI 8360 - Data Science Practicum course during the Spring 2019 semester. The section underneath gives the problem definition, and the approach Team Hopper followed in addressing this problem.
<br><br>
**Authors:**  [Aashish Yadavally](https://github.com/aashishyadavally), [Caleb Crumley](https://github.com/crumleyc), [Rutu Gandhi](https://github.com/rutugandhi).
* ![Sample train image and mask](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/NeuronTrain.png)

The goal with this project was to detect the regions of neurons, in the given dataset containing images of the brain. To build a model that can detect a neuron regardless if it is firing or not. The dataset contained 19 different folders containing time series images of neurons for training. Each folder, or sample, belonged to one individual and contained over 3000 images.

When the user runs the program, they have the option to preprocess the images for each individual set, before they are used for training. There are 9 samples that are used for testing and evaluating the model's accuracy. In order to train the model, the results were contained in JSON files that had the sample's name and a list of coordinates for each neuron within that sample (regions' files). 

This project took the approach of using NonNegative Matrix Factorization and implementing a deep learning model, a UNet. The UNet is used to reduce down the training images to it's important features and built back up to a mask revealing the predicted regions for the sample. The NMF also extracts the features of the images, i.e. the neurons, by reducing the dimensionality. For more detailed descriptions about the preprocessing steps, the approaches we took, and the results we achieved, look at the other wiki pages linked below:
  1. [Preprocessing](https://github.com/dsp-uga/team-hopper-p3/wiki/1.-Data-Preprocessing)
  2. [UNet](https://github.com/dsp-uga/team-hopper-p3/wiki/3.-U-Net)
  3. [Matrix Factorization Techniques](https://github.com/dsp-uga/team-hopper-p3/wiki/3.-Matrix-Factorization-Techniques)
  4. [Results](https://github.com/dsp-uga/team-hopper-p3/wiki/5.-Results)
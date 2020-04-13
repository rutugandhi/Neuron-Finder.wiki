Olaf Ronneberger et al., proposed <a href = https://arxiv.org/pdf/1505.04597.pdf > U-Net: Convolutional Networks for Biomedical Image Segmentation </a> which uses data augmentation techniques and performs image segmentation on the small training sets, unlike other deep networks which require lot more training samples. 
It is a convolutional network architecture for fast and precise segmentation of images. Up to now it has outperformed the prior best method (a sliding-window convolutional network) on the ISBI challenge for segmentation of neuronal structures in electron microscopic stacks.

The provided model is basically a convolutional auto-encoder, but with a twist - it has skip connections from encoder layers to decoder layers that are on the same "level". See picture below (note that image size and numbers of convolutional filters in this tutorial differs from the original U-Net architecture).

![](https://github.com/dsp-uga/team-cragg/blob/master/Image/unet.jpg)

This deep neural network is implemented with Keras functional API, which makes it extremely easy to experiment with different interesting architectures.


## Implementation of U-net: Assumptions and Problems Faced
* We used '[Dice Coefficient Loss](https://arxiv.org/pdf/1606.04797v1.pdf)' as the loss function, 'Dice Coefficient' as the metric function, and Dropout as the regularization parameter in the UNet model.
[[GAN]], [[LAPGAN]], [[DCGAN]], [[biGAN]]

* [Energy-Based GAN](https://arxiv.org/pdf/1609.03126.pdf): Use auto-encoder as D
* [Conditional GAN](https://arxiv.org/pdf/1411.1784.pdf): the conditional version of generative adversarial nets, which can be constructed by simply feeding the data, y, we wish to condition on to both the generator and discriminator. We show that this model
can generate MNIST digits conditioned on class labels.
 * A set of applications of Conditional GAN: [Image-to-Image Translation with Conditional Adversarial Networks](https://github.com/phillipi/pix2pix)
* [CoGAN](http://papers.nips.cc/paper/6544-total-variation-classes-beyond-1d-minimax-rates-and-the-limitations-of-linear-smoothers.pdf): Generate a pair of images
* [Semantic Segmentation using Adversarial Networks](https://arxiv.org/pdf/1611.08408.pdf): We train a convolutional semantic segmentation network along with an adversarial network that discriminates segmentation maps coming either from the ground truth or from the segmentation network.
* [Improved techniques for training GANs](http://papers.nips.cc/paper/6125-robust-k-means-a-theoretical-revisit.pdf): Ian Goodfellow's summary in 2016 NIPS, with [code](https://github.com/openai/improved-gan)
* [Generating Videos with Scene Dynamics](http://web.mit.edu/vondrick/tinyvideo/paper.pdf)
 - generate 2D background and 2D+T foreground separately and combine them with a mask
 - [project page](http://web.mit.edu/vondrick/tinyvideo/)
* Current challenge: hard to train. (Why?)
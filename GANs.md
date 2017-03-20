[[GAN]], [[LAPGAN]], [[DCGAN]], [[biGAN]]

* [Energy-Based GAN](https://arxiv.org/pdf/1609.03126.pdf): Use auto-encoder as D
* [StackGAN](https://arxiv.org/pdf/1612.03242.pdf): text to-image GAN. The proposed method decomposes the synthesis process into two more manageable stages. Stage-I GAN draws the object following basic colors and shape constraints from
given text descriptions, and Stage-II GAN corrects the defects in Stage-I results and adds more photo-realistic details. ([code](https://github.com/hanzhanggit/StackGAN))
* [Conditional GAN](https://arxiv.org/pdf/1411.1784.pdf): the conditional version of generative adversarial nets, which can be constructed by simply feeding the data, y, we wish to condition on to both the generator and discriminator. We show that this model can generate MNIST digits conditioned on class labels.
 * A set of applications of Conditional GAN: [Image-to-Image Translation with Conditional Adversarial Networks](https://github.com/phillipi/pix2pix)
* [CoGAN](http://papers.nips.cc/paper/6544-total-variation-classes-beyond-1d-minimax-rates-and-the-limitations-of-linear-smoothers.pdf): Generate a pair of images
* [Semantic Segmentation using Adversarial Networks](https://arxiv.org/pdf/1611.08408.pdf): We train a convolutional semantic segmentation network along with an adversarial network that discriminates segmentation maps coming either from the ground truth or from the segmentation network.
* [Improved techniques for training GANs](http://papers.nips.cc/paper/6125-robust-k-means-a-theoretical-revisit.pdf): Ian Goodfellow's summary in 2016 NIPS, with [code](https://github.com/openai/improved-gan)
* [Generating Videos with Scene Dynamics](http://web.mit.edu/vondrick/tinyvideo/paper.pdf)
    *    generate 2D background and 2D+T foreground separately and combine them with a mask
    *    [project page](http://web.mit.edu/vondrick/tinyvideo/)

* [3D GAN](http://3dgan.csail.mit.edu/)

* [GAN to train a denoiser](https://arxiv.org/pdf/1702.00403.pdf) 
    *    Train a denoiser to clean up astronomical images
    *    Insight: GAN can be used to replace **ANY** traditional heuristic loss. For example, traditional deep neural network denoiser may evaluate the L1 difference between GroundTruthCleanImage and DenoisedImage; now we can adopt GAN by simply adding a discriminator to improve the denoiser learning. 
         * This trick is particularly useful for training network that generates high dimensional output e.g., images or videos; for networks that generate a classification label or a regression score for an image, this may not provide much improvement. 

* Current challenge: hard to train. (Why?)


[How to Train a GAN? Tips and tricks to make GANs work](https://github.com/soumith/ganhacks)

[NIPS2016 talk](http://www.jiqizhixin.com/article/1969)
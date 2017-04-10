* 2014, Going deeper with convolutions
* won the 2014 ImageNet
* http://arxiv.org/pdf/1409.4842v1.pdf 
* Inception was the first architecture which improved results by design not by simply going deep.

The Idea of inception was to use different sized filters on the same image(i.e. 1*1, 3*3, 5*5) and then concatenating the feature to generate a more robust representation. So, this is how it was initially proposed.
![Naive inception module which was replaced by a sophisticated one later](http://cv-tricks.com/wp-content/uploads/2017/03/naive_inception_module2.png)

However, 1*1 convolutions were added later and inception module that worked was:
![Refined Inception module](http://cv-tricks.com/wp-content/uploads/2017/03/inception_module-1.png)

 You can imagine this better with this image below:
![Inception module visualized: On the left is input which is “looked” in difference chunks and final output is a concatenation of all 3](http://cv-tricks.com/wp-content/uploads/2017/03/inception_module.png)

* https://arxiv.org/pdf/1711.10275.pdf
* Motivation: convolution on high dimensional data should exploit the sparsity
* Problem of prior work: they “dilate” the sparse data in every layer by applying “full” convolutions. => lose sparsity gradually
* This work presents a sparse convolution operation that helps design networks that keep the same level of sparsity throughout the network.
* termed "submanifold sparse convolution"
* each layer determines the set of active states in the next layer; only active sites are calculated in the next layer
* result: low FLOPs, low memory
* VoxNet2017 is considered as a special case of sparse convolution

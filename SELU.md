SELU (SELF-NORMALIZATION NEURAL NETWORK)

* https://data-sci.info/2017/06/11/%E6%9C%80%E6%96%B0%E6%BF%80%E6%B4%BB%E7%A5%9E%E7%B6%93%E5%85%83self-normalization-neural-network-selu/
* To overcome gradient vanishing, people did:
* * better initialization s.t. 讓輸出層的值在線性的activation neuron會有長得像Gaussian(0,1)的分佈。
* * Batch Normalization[3]:簡單來說就是既然想要Gaussian(0,1)，那就每層都做一個吧。直覺上解釋就是每層去normalize他，此外又加上了兩個model可以學出來的參數來決定normalize的程度。這是目前在訓練深度神經網路中最常見的做法。
* * SELU從本質上去改進Activation Neuron，讓他在數學上具有自動讓輸出值收斂到 mean = 0, std =1，即便是在有noise的情況下。而就算std不收斂到1，作者們也給出了上下界。
 * * * 原始論文([Arxiv](https://arxiv.org/pdf/1706.02515.pdf)) (題外話:共同作者之一Hochreiter也是LSTM的共同作者)
 * * * code([Github](https://github.com/bioinf-jku/SNNs))
 * * * 作者教你怎麼算λ,α的Code([Github](https://github.com/bioinf-jku/SNNs/blob/master/getSELUparameters.ipynb))
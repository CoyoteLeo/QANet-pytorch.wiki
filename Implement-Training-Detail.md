Implement
===
> We employ two types of standard regularizations. First, we use L2 weight decay on all the trainable variables, with parameter λ = 3 × 10−7. We additionally use dropout on word, character embeddings and between layers, where the word and character dropout rates are 0.1 and 0.05 respectively, and the dropout rate between every two layers is 0.1. *We also adopt the stochastic depth method (layer dropout) (Huang et al., 2016) within each embedding or model encoder layer, where sublayer l has survival probability pl = 1− Ll(1−pL) where L is the last layer and pL = 0.9.* The hidden size and the convolution ﬁlter number are all 128, the batch size is 32, training steps are 150K for original data, 250K for “data augmentation × 2”, and 340K for “data augmentation × 3”. The numbers of convolution layers in the embedding and modeling encoder are 4 and 2, kernel sizes are 7 and 5, and *the block numbers for the encoders are 1 and 7*, respectively. We use the ADAM optimizer (Kingma & Ba, 2014) with β1 = 0.8, β2 = 0.999, ǫ = 10−7. We use a learning rate warm-up scheme with an inverse exponential increase from 0.0 to 0.001 in the ﬁrst 1000 steps, and then maintain a constant learning rate for the remainder of training. Exponential moving average is applied on all trainable variables with a decay rate 0.9999

* optimizer
    * Adam
    * L2 weight decay parameter λ = 3 × 10−7
    * β1 = 0.8, β2 = 0.999
    * ǫ = 10e−7
    * warm-up
        *  warm-up scheme with an inverse exponential increase from 0.0 to 0.001 in the ﬁrst 1000 steps, and then maintain a constant learning rate for the remainder of training
* model
    * dropout
        * word embedding: 0.1
        * character embeddings: 0.05
        * between layers: 0.1
    * hidden size: 128
    * convolution
        * ﬁlter number: 128
        * embedding:
            * layers: 4
            * kernel size: 7
        * modeling encoder:
            * layers: 2
            * kernel size: 5
* train
    * batch size: 32
    * training step
        * 150K for original data
        * 250K for “data augmentation × 2”
        * 340K for “data augmentation × 3”
    * EMA
        * Exponential moving average is applied on all trainable variables with a decay rate 0.9999
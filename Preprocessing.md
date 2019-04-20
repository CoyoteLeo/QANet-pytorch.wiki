Preprocessing
===
## Preprocessing detail
> We use the NLTK tokenizer to preprocess the data. The maximum context length is set to 400 and any paragraph longer than that would be discarded. During training, we batch the examples by length and dynamically pad the short sentences with special symbol <PAD>. The maximum answer length is set to 30. We use the pretrained 300-D word vectors GLoVe (Pennington et al., 2014), and all the out-of-vocabulary words are replace with <UNK>, whose embedding is updated during training. Each character embedding is randomly initialized as a 200-D vector, which is updated in training as well.
1. NLTK tokenizer
    * use spacy instead
2. The maximum context length is set to 400 and any paragraph longer than that would be discarded
3. The maximum answer length is set to 30  and any answer longer than that would be discarded
4. pretrained 300-D word vectors GLoVe
5. character embedding is randomly initialized as a 200-D vector

## augmentation
> We generate two additional augmented datasets obtained from Section 3, which contain 140K and 240K examples and are denoted as “data augmentation × 2” and “data augmentation × 3” respectively, including the original data.


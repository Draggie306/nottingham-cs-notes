


Probability distribution: if there is no occurrence of a phrase, word, sentence etc, then multiplying 0 by anything will be 0. To resolve this, we use a sort of additive smoothing 

### RNNs

Elman and Jordan networks are similar: 

The output in each step is thr distribution over words, and we measure the distance between this and the distance we are supposed to be observing, to calculate the cross-entropy loss. 

#### Challenges
- Vanishing gradient: computers cannot store numbers too low, so multiplying e.g. 0.000000001 by itself hundreds of times creates a really small number that cannot be represented.
- Exploding gradient: high numbers that get repeatedly multiplied become too large to store.

### Neural language models
Smart machines that don't use data well, will always be beaten by dumber machines that use data effectively. 

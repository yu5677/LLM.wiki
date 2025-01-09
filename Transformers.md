

Youtube videos on Transformers:

1. Transformer Neural Networks, ChatGPT's foundation, Clearly Explained!!! (https://www.youtube.com/watch?v=zxQyTK8quyY)
- The minimalist to understand how Transformer works technically, simplified version of each component and how they are connected, easy to understand from a high level and not lost in too much details. 
- All essential components covered, good explanation to make every step 'intuitive'.
    - Encoder: 
        - One module: word embedding -> position embedding -> self-attention -> residual connection (can be computed in parallel for each token)
        - Above module can have multiple ones in parallel to capture different information. In each module the Weights of QKV are the same.
    - Decoder: 
        - One module: start with EOS or SOS (one single token) -> repeat Encoder module to get represented vector -> attention between input and output -> represented vector
        - Above module can have multiple ones for same reason.
        - N above modules' output vector then stack together (into longer vector) to go into a classifier, which outputs a most probable word/ token.
        - Above loop are recursive.


2. Illustrated Guide to Transformers Neural Network: A step by step explanation (https://www.youtube.com/watch?v=4Bdc55j80l8)
- More scientific/ paper style with technical terms, very good illustration.
- How at the end of each decoder loop it outputs a token: end of decoder in each loop is like a classifier, if there are 10k tokens in the vocabulary, then last component is a classifier of 10k classes, each loop will output a most probable token. Then this token will be added/ appended in the already output sequence, and starts another loop of decoder.
- Mask on QK matrix is only used in decoder's self attention, to prevent from peaking the future words/ tokens.

3. https://www.youtube.com/watch?v=wjZofJX0v4M

4. https://www.youtube.com/watch?v=XfpMkf4rD6E&t=4s



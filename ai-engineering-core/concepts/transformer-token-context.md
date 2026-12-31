### Transformer
A transformer is a neural network architecture that processes sequences of data—like text, audio, or images by weighing how every element relates to every other element at once. Instead of reading one step at a time like older recurrent models (RNNs/LSTMs), it uses self-attention so training and inference can run in parallel across GPUs.

### Inference
Inference is the stage where a trained model runs on new, real-world data to make a prediction or generate an output - like answering a prompt.

### Parameters
Parameters in AI are the internal numerical values a model learns during training, mostly weights and biases, that shape how it turns inputs into outputs.

### Tokens
Numerical representation of a word/multiple words/fragment of words.
Generally more common words are one token each and less commnon words or invented words get broken into multiple tokens.

Rule of thumb:
1 token = ~ 4 characters
1 token = ~ 0.75 words
1000 tokens = ~ 750 words

### Context Window
Context window is basically the max number of tokens a model can consider when generating the next token.
Context increases more the conversation increases. Every call to LLM is stateless as it doesn't have any memory.
Every time it gets an input, the input becomes, the user input + all the older conversation which happened.
and the output is the output it gives + the reasoning or thinking it does to generate the output.
All these input and output makes the context and every model has a fixed context window, it can't exceed that.

### API Cost
API Cost is calculated with input token + output token. Different model has different pricing based on 1M input token and similarly 1M output tokens.
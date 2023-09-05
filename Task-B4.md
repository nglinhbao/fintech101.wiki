# Machine learning 1

The functions that are related to the training machine learning model are kept in train.py file

## Function that takes as input several parameters including the number of layers, the size of each layer, and the layer name and returns a Deep Learning model

This function below, create_model, is designed to create a deep learning model with configurable parameters for tasks involving sequential data.

<img width="694" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b39403bd-f270-4272-a23d-9a28e6eca07e">

First, I initialized a Sequential model, which is a linear stack of layers.

<img width="230" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/3c9a6672-de0c-490e-bb3a-4db6aa06eec5">

Then, it begins a loop to create multiple layers based on the n_layers parameter, allowing the users to customize the depth of the model.

<img width="367" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8f244d33-18a2-4f1f-9bd9-660d72287c11">

When looping through the first layer, if bidirectional is selected, it adds a Bidirectional wrapper around the specified recurrent layer name (LSTM, RNN or GRU). Otherwise, it adds a single-directional LSTM, RNN or GRU layer. The `return_sequences=True` argument means that this layer returns sequences, which is common in sequence prediction tasks. The `batch_input_shape` argument is used in the first layer to specify the shape of the input data that the model expects. The first layer often requires an input shape specification because the model needs to know the shape of the input data in the first place.

The following layers are relatively similar, except for `return_sequences=False` and no `batch_input_shape` argument.

The hidden layers follows the same code as the first layer, but there is no `batch_input_shape` argument.

After each layer, it creates a Dropout layer to prevent overfitting.





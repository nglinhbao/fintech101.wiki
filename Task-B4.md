# Machine learning 1

The functions that are related to the training machine learning model are kept in train.py and test.py file

## Function that takes as input several parameters including the number of layers, the size of each layer, and the layer name and returns a Deep Learning model.

This function below, create_model, is designed to create a deep learning model with configurable parameters for tasks involving sequential data.

<img width="694" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b39403bd-f270-4272-a23d-9a28e6eca07e">

First, I initialized a Sequential model, which is a linear stack of layers.

<img width="230" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/3c9a6672-de0c-490e-bb3a-4db6aa06eec5">

Then, it begins a loop to create multiple layers based on the n_layers parameter, allowing the users to customize the depth of the model.

<img width="367" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8f244d33-18a2-4f1f-9bd9-660d72287c11">

When looping through the first layer, if bidirectional is selected, it adds a Bidirectional wrapper around the specified recurrent layer name (LSTM, RNN or GRU). Otherwise, it adds a single-directional LSTM, RNN or GRU layer. The `return_sequences=True` argument means that this layer returns sequences, which is common in sequence prediction tasks. The `batch_input_shape` argument is used in the first layer to specify the shape of the input data that the model expects. The first layer often requires an input shape specification because the model needs to know the shape of the input data in the first place.

<img width="900" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f4678b08-4b88-4e17-8e20-caebeb865738">

The following layers are relatively similar, except for `return_sequences=False` and no `batch_input_shape` argument.

<img width="595" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/02946204-0af2-44e9-a766-2ee544337b08">

The hidden layers follow the same code as the first layer, but there is no `batch_input_shape` argument and `return_sequences=True`.

<img width="587" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/30b854f4-ad82-4c56-8527-adc025a82374">

After each layer, it creates a Dropout layer to prevent overfitting.

<img width="244" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/6d295723-9da1-47fa-b7fb-3b762022bc59">

Finally, it adds a Dense layer with a linear activation function as the output layer.

<img width="494" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f884f081-0ddf-4702-bd66-29d49437d2f3">

## Function to experiment with different DL networks (e.g., LSTM, RNN, GRU, etc.) and with different hyperparameter configurations (e.g. different numbers of layers and layer sizes, number of epochs, batch sizes, etc.)

### Create a train_model function

This function takes model (from create_model function), model_name (from load_data function), df (from load_data function), batch_size and epochs as parameters.

<img width="468" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/cec1781c-f45e-4549-ace1-6b6dbcf6831f">

This section initializes a ModelCheckpoint callback, which is used to save the model's best weights during training.

`os.path.join` is used to create the file path for saving the model weights.

<img width="785" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/bd8990fd-043e-4e64-b99d-b648972d44e2">

TensorBoard callback is a visualization tool that allows users to monitor and visualize various aspects of their model's training. It's configured to log data in the "logs" directory with the provided model name.

<img width="535" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/2ed7adb5-4b9b-4d37-8c64-92799d8c19e4">

Finally, this section trains the model using the training data and validates it using the testing data. batch_size and epochs are used for training.

The callbacks parameter is used to specify the callbacks to be used during training, including ModelCheckpoint and TensorBoard.

The training history (e.g., loss and metrics at each epoch) is stored in the history variable.

<img width="526" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b45d6031-b723-405b-87ef-4e43908c3c35">

### Create test_model function

`plot_graph(test_df, lookup_step)`: This function plots the true close price (in blue) along with the predicted close price (in red) for a given test_df DataFrame.

<img width="582" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/20d8ad3c-6780-4c32-9297-74ef21cc1fac">

`get_final_df(model, data, scale, lookup_step)`: This function takes a trained model, a dataframe (data), scale boolean, and a lookup_step value. It constructs a final df that includes Adj Close, Adj Close_{lookup_step}, true_Adj Close_{lookup_step}, buy_profit, sell_profit.

<img width="895" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/9943f98a-b208-44b9-82a9-39c42e9d7c92">

`predict(model, data, n_steps, scale)`: Given a model, data dataframe, a number of steps (n_steps), and scale boolean, this function predicts the future price. It takes the last sequence of data, makes a prediction, and optionally scales the result back to the original price range.

<img width="762" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/494cd603-fd7e-4e49-a4d2-98809d99d823">

`test_model(data, model, model_name, scale, lookup_step, loss_name, n_steps)`: This is the main function for testing and evaluating the model. It loads the optimal model weights from a specified file, evaluates the model on the test data, calculates various metrics, and prints the results. It also plots a graph comparing actual and predicted prices and saves the results to a CSV file.

![image](https://github.com/nglinhbao/fintech101/assets/110576552/7f5425c4-4194-4454-a826-02dfa021a55e)

## Modify main.py

In the main code create_model, train_model and test_model are implemented. There is also a boolean train if the user want to train a new model or use the trained model that is stored in the results folder.

<img width="604" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/11a7c962-4e46-460a-a5b6-c1e8c6cbb1e1">

Many parameters are set in main.py so they can be passed to the functions.

<img width="554" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/49bddd43-75c8-45fd-9224-1b4d3b07c3dd">

## Testing DL models and model training

Model and training parameters

<img width="291" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b7197f75-1866-4b56-bd67-1fddac2ead9b">

### GRU

<img width="640" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f133bb4f-05b6-41c0-b75e-7a0e9b0f9661">

<img width="752" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/e1c3ffee-109a-4757-85bb-35aa6d9e64f4">

### LSTM

<img width="649" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/2ad136a1-7efe-4cad-a3f5-9f02e2387302">

<img width="752" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/0738cfcc-a43d-4e95-a719-e8f240aa1db3">

### RNN 

<img width="692" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/858ffd01-823c-40fa-a2eb-44dcda1332d5">

with UNITS=150:

<img width="752" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b7fa9db5-df7c-4290-91de-f437ad12b9e9">

with UNITS=256:

<img width="752" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/06a2819c-3697-4d47-b8da-038db9d484f0">

Consequently, configuring with units=150 results in a better prediction. This may be due to the model being overfitting for units=256.
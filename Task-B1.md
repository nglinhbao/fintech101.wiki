# Setup environment and requirements file

In order to launch a virtual environment, I need to download a tool (virtualenv or conda). In this assignment, I choose virtualenv.

First of all, I download virtualenv using pip3:

`pip3 install virtualenv`

<img width="1213" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/7ce67b82-f0a1-43bc-87f6-a246a0492267">

Create a new virtual environment:

`virtualenv taskb1`

<img width="1212" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f16cade2-d567-4c50-ba1e-7b96ba89ae38">

Then, I activate the environment:

`source taskb1/bin/activate`

<img width="463" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/bedc0571-e19b-4d4b-8020-eab50aa96df4">

As we need to use the libraries including: 
* numpy
* matplotlib
* pandas
* tensorflow
* scikit-learn
* pandas-datareader
* finance

We will use requirements.txt to download those libraries using the command:

`pip3 install -r requirements.txt`

<img width="1220" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/9923514c-41af-478c-9959-4061e1555037">

# Attempts to test v0.1

To run the provided v0.1 code, we just simply press the run button. The program will train the Machine Learning model through 25 epochs and results in a graph in SciView window

<img width="1380" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/64e68ed9-0b94-459c-b210-96325ead0614">

# Attempts to test P1

Basically, P1 code works similarly to v0.1. 

Firstly, we need to change the directory to fintech101 to activate the virtual environment for P1 project. 

<img width="594" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/6be8b1a6-1fa3-4027-babe-91409ba9da93">

We supposedly can run the P1 code at this stage. However, there is a library missing in requirements.txt, which is yahoo_fin. Therefore, we need to add yahoo_fin to requirements.txt file:

<img width="338" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8a47ff41-ea31-4a24-a68b-bf02381e9ff8">

After that, I use `pip3 install -r requirements.txt` again to download yahoo_fin.

Now we can successfully run train.py and test.py:

<img width="1270" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f1a6a114-2fa4-41ab-9955-a48fb0942348">

# Understanding of v0.1 code

The v0.1 code implements stock price prediction using recurrent neutral neutral (RNN) and LSTM (Long Short-term memory) layers. The code provides the following steps:

## Importing libraries

The necessary libraries such as NumPy, Matplotlib, pandas, TensorFlow, and yfinance are imported.

<img width="565" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b4dc8024-6ce7-4563-9cd0-c23f9f5c8eb2">

## Loading data

<img width="631" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/59829c05-1280-4107-9d46-ec9ca06b6cda">

At this stage, the program load the data of Tesla from "yahoo" data source and use the data from '2015-01-01' to '2020-01-01' to train the model. The data will be loaded to "data" variable

## Preparing data

<img width="689" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/34ed0bbb-6347-4e2e-ac28-a5fc2fcceaa6">

The closing prices are chosen from the downloaded data, which are scaled and normalized using a MinMaxScaler. The data is then reshaped into sequences for input into the LSTM model. 60 days is the number of days that is chosen for training prediction.

## Building model

<img width="758" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/bae7e74d-9e83-4c24-a3cd-ce79ed792628">

TensorFlow Keras API is used to build a sequential neural network model. It consists of three LSTM layers with dropout regularization and a dense output layer.

## Training the model

<img width="656" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/33287390-32fe-4c8b-be5a-35f64ed06d12">

The model is trained using the training data, which consists of sequences of historical stock prices. The loss function used for optimization is "mean squared error", and the model is trained for 25 epochs.

## Testing the model

<img width="738" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/50612ec3-93ad-404e-a7a4-489a3e762221">

Historical stock price data from '2020-01-02' to '2022-12-31' is loaded for testing the trained model's performance. The model inputs are prepared, and predictions are made using the trained model. The predictions are then scaled back to the original range.

## Plotting results

<img width="706" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/67b9e48e-45fe-4e99-916e-650a0614f8de">

The actual and predicted stock prices are plotted using Matplotlib for visual comparison.

##Predicting the next day

<img width="693" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/388de1e8-6bb4-4550-aafe-eeb2a35a7717">

The model is used to predict the stock price for the next day based on the most recent historical data.

# Attempts to run P2

<img width="1212" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8d5b92bb-f1d6-4268-a60a-b736e3369f4f">

<img width="555" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/cf51e7a1-7bf9-4a64-9d61-7929ca08e9b7">

<img width="587" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/d7d5ccd5-576d-434a-904d-3ff15ae6d7d7">

<img width="1219" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/afa40102-ce57-46ef-989d-cf3671154901">

<img width="1217" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/f956c27f-97aa-4117-bc70-0f109b5e88a0">

<img width="625" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/6d860a6b-564e-4123-a300-c5f7ed1491ee">

<img width="1218" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/1fad6556-e595-4c3d-9423-8af679e380bd">

`from keras.layers import BatchNormalization`




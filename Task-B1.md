# PDF link: 

https://liveswinburneeduau-my.sharepoint.com/:b:/g/personal/103842645_student_swin_edu_au/EQ2XstcXIW5DnoElTkAHTJoBGI2RP9JFYYMDjh0Og_iW5A?e=GhEiU7

# Setup environment and requirements file

In order to launch a virtual environment, I need to download a tool (virtualenv or conda). In this assignment, I choose virtualenv.
First of all, I download virtualenv using pip3:

`pip3 install virtualenv`

<img width="1078" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/e6af1139-f034-4c00-917c-fd9224c13d28">

_Figure 1. Installing virtualenv_

Create a new virtual environment:

`virtualenv env`

<img width="1012" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/02071444-e7cd-41b4-97bb-45268a8d7fe7">

_Figure 2. Starting a virtualenv_

Then, I activate the environment:

`source env/bin/activate`

<img width="785" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/21c0f4f6-ac70-49cc-a453-244895f3cff9">

_Figure 3. Activating virtualenv_

As we need to use the libraries including:

•	numpy
•	matplotlib
•	pandas
•	tensorflow
•	scikit-learn
•	pandas-datareader
•	finance

We will use requirements.txt to download those libraries using the command:

`pip3 install -r requirements.txt`

<img width="1151" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b2b2483d-1ebf-4793-877c-cfb7bdea833b">

_Figure 4. Downloading requirements.txt_

# Attempts to test v0.1

To run the provided v0.1 code, we just simply press the run button. The program will train the Machine Learning model through 25 epochs and results in a graph in SciView window.

 

_Figure 5. Running v0.1_

# Attempts to test P1

We supposedly can run the P1 code at this stage. However, there is a library missing in requirements.txt, which is yahoo_fin. Therefore, we need to add yahoo_fin to requirements.txt file:
 


_Figure 6. Adding yahoo_fin_

After that, I use pip3 install -r requirements.txt again to download yahoo_fin.
Now we can successfully run train.py and test.py:
 

_Figure 7. Running P1_

# Understanding of v0.1 code

The v0.1 code implements stock price prediction using recurrent neutral neutral (RNN) and LSTM (Long Short-term memory) layers. The code provides the following steps:

## Importing libraries

The necessary libraries such as NumPy, Matplotlib, pandas, TensorFlow, and yfinance are imported.
 


_Figure 8. Importing libraries_

## Loading data
 


_Figure 9. Loading data_

At this stage, the program load the data of Tesla from "yahoo" data source and use the data from '2015-01-01' to '2020-01-01' to train the model. The data will be loaded to "data" variable.

## Preparing data
 


_Figure 10. Preparing data_

The closing prices are chosen from the downloaded data, which are scaled and normalized using a MinMaxScaler. The data is then reshaped into sequences for input into the LSTM model. 60 days is the number of days that is chosen for training prediction.
Building model
 


_Figure 11. Building model_

TensorFlow Keras API is used to build a sequential neural network model. It consists of three LSTM layers with dropout regularization and a dense output layer.

## Training the model
 


_Figure 12. Training model_

The model is trained using the training data, which consists of sequences of historical stock prices. The loss function used for optimization is "mean squared error", and the model is trained for 25 epochs.
Testing the model
 


_Figure 13. Testing model_

Historical stock price data from '2020-01-02' to '2022-12-31' is loaded for testing the trained model's performance. The model inputs are prepared, and predictions are made using the trained model. The predictions are then scaled back to the original range.

## Plotting results
 


_Figure 14. Plotting results_

The actual and predicted stock prices are plotted using Matplotlib for visual comparison.

## Predicting the next day
 


_Figure 15. Predicting next day_

The model is used to predict the stock price for the next day based on the most recent historical data.

# Attempts to run P2

Because this code base does not use the latest versions of Python’s libraries, there are many modifications for the code.

Firstly, `$ bash init.sh` needs to be implemented to create the environment and download the libraries.
However, as there is no requirements.txt file, we need to create a blank requirements.txt file to run and find out what libraries are missing. In this case, there are: pandas, matplotlib, mplfinance, arrow, pandas_datareader, yfinance, tensorflow, keras, scikit-learn. We need to add these libraries to the requirements.txt after that.
 


_Figure 16. Errors of missing libraries_
 


_Figure 17. Libraries in requirements.txt_

When running ‘$ python runallfromlist.py tw50.csv 20 50’, a warning occurs. Therefore, we need to replace any line contains “mpl_finance” to “mplfinance”.

 

_Figure 18. Error about mpl_finance_

The attribute ix has been deprecated in recent versions of pandas. We need to update the code where the ix attribute is used. Instead of df.ix, we should use df.iloc or df.iloc, depending on the intended behavior.

 

_Figure 19. Error of df.ix_

 

_Figure 20. Code after replacing df.ix to df.iloc_

SyntaxWarnings with "is not": These warnings suggest that you should use "!=" instead of "is not" with a literal.

 

_Figure 21. Error of “is not”_

 

_Figure 22. Code after replacing “is not” to “!=”_

The error below indicates that the tensorflow module doesn't have an attribute named ConfigProto. This typically happens when there are version compatibility issues between your code and the installed TensorFlow version.

In TensorFlow 2.x, the way to configure the session has changed. The ConfigProto attribute is not present in TensorFlow 2.x anymore.

 

_Figure 23. Error of “ConfigProto”_

On an Apple M1 chip-based Macbook, you need to make adjustments for TensorFlow to work properly. Apple M1 Macs use Apple's ARM-based architecture, and TensorFlow requires a bit of setup to run efficiently on them.

 

_Figure 24. Replacement of “ConfigProto”_

It seems that you are using code that is intended for an older version of Keras that used the keras.layers.normalization module. In newer versions of Keras (TensorFlow 2.x), the BatchNormalization layer is located in the keras.layers module directly, so we don't need the .normalization part.

 

_Figure 25. Error of importing a library_

Consequently, we need to change from ‘from keras.layers.normalization import BatchNormalization’ to ‘from keras.layers import BatchNormalization’.


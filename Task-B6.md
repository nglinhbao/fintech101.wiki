In this week's task, I created 3 more models, which are SARIMA, ARIMA, Random Forest, and XG Boost. Then, I merged them into a single ensemble model. Ensembling model takes advantage of many models and merge them together to get the best results.

# Creating models

## SARIMA

First, I created a data_processing_SARIMA.py to process the raw data.

The dataframe is first transformed into a series and uses interpolate function to fill in the missing dates. This action was done because the SARIMA and ARIMA model requires consecutive data. Then it takes out the Adj Close column because this is a univariate model. Finally, the data is split into train and test datasets based on the breakpoint date.

<img width="538" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/3d0da2c9-6cba-4583-928c-ca320026c436">

Secondly, SARIMA.py file is created to create and train model.

The function calculate_step_wise_SARIMA is used to find the best sets of pdq and PDQ. Then the sets are used for training and predicting the data.

The result is then plotted into the graph using plot_graph function.

<img width="626" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/bfea38fa-74fd-4a7a-b3b3-6ee209b35af9">

## ARIMA

ARIMA works quite similar to SARIMA. However, I need to implement the data lookup function to check if the data is stationary. If not, the data is then passed into rolling_func function.

The function calculate_step_wise_SARIMA is used to find the best sets of pdq. Then the sets are used for training and predicting the data.

<img width="615" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/c6ece5e0-b331-42b2-a3e5-01727782b22c">

## Random forest

First I created data_processing_RF.py file, which is used for both Random Forest and XGB. The file is quite similar to data_processing_LSTM, but there are no sequences and targets.

Then the RF.py file was created to find the best n_estimators, max_depth, min_samples_split, min_sample_leaf, train accuracy and test accuracy (hyper_parameter_tuning_RF).

After that, the parameters are then passed into train_model_RF to train and predict. The data is then plotted as the figure below.

<img width="606" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/efeb771b-b6b8-4492-a158-707e87e7e749">

## XG Boost 

XG Boost works similarly to RF as it uses the data_processing_RF.py file and the code for XGB.py is mostly the same to RF.py.

The result is plotted below.

<img width="582" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/a03721ca-a252-4caa-8f5d-9f98d45e49bb">
 
# Ensemble model

The code will loop through the CELLS array and append the result into the forecast_results array.

<img width="1260" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/1ecce80a-aa34-4494-aa31-9f9b034b0ad6">

After looping the results of the models will then be merged into merged_df. At the last stage, the Final_Forecast is calculated by averaging the results.

<img width="616" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/ace2ee7b-4bc8-4e14-8086-f5e57c7f1eef">

The final result of ensemble models (SARIMA/LSTM):

<img width="440" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/daa468d5-56aa-459e-8db2-8aba5c673213">

The final result of ensemble models (ARIMA/SARIMA/Random Forrest/LSTM/RNN/GRU, XGB):

<img width="564" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/1ff96d4e-5546-4de9-b883-334ae2e004e9">



In this week's task, I added the features of multivariate and multistep prediction functions.

As the modification appears in multiple files, the users still can modify the variables of K_DAYS, FEATURE_COLUMNS, and N_STEPS in main.py to personalize the multivariate and multistep prediction.

# Multivariate 

The multivariate part of the code is in the following lines:

<img width="333" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/281ca553-8a30-40a9-9408-eb54a83fd5cd">

The columns that are assigned to feature_columns will be used as the multivariate input for the model.

# Multistep

## Data processing

In order to perform these tasks, I needed to create a function reprocessing the data.

<img width="844" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/28d57a01-4f56-419d-9a42-83d26de3c3b1">

The important part of the code is the following lines:

<img width="443" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/04ec62c4-1967-4069-8600-cc756a92f727">

These codes are used to create sequence data that store the sequences that can be passed into the machine learning models.

Example: If we want to predict 3 days into the future and n_step=4

Input:  
[1,2,3,4,5,6,7,8,9,10] (days)

Input preprocessed:
X:[1,2,3,4],[2,3,4,5],[3,4,5,6],... 
y:[5,6,7],[6,7,8],[7,8,9],...

(X uses the input columns and Y uses the target column; the numbers are the days that the sequences use)

<img width="822" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/748070ad-0008-43f9-bc0e-50e5322425e3">

In addition, in the code, I left out the last n_step sequence and stored it in last_sequence, which will be used later to predict the values of k_days in the future.

## Model training

The k_days variable is then used into create_model function as a parameter:

<img width="771" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/2643596d-293c-43b9-904d-7b4b8042e8d5">

k_days is used as units parameter of the Dense layer in order to predict k future values.

<img width="530" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/23de1889-74f8-4da9-a698-5e4427cbdb61">

## Result testing

After receiving the prediction values, the y_test and y_pred values are transformed into initial form.

<img width="687" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/e6ae1009-6dc4-4237-8f32-ea288d47a316">

To make get_final_df handles with the k_days_prediction array, the test_df will create more columns with respect to the number of k_days.

<img width="404" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/d2ca1f22-8c27-4a37-8034-4dedc8c821f7">

The data is then be reindexed as the train_test_split shuffles the data frame.

<img width="261" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/2065f13b-41d7-4ae0-b61f-6f755864ac83">

In order to make a prediction for the future k_days value, the last_sequence that was created before will be used.

<img width="770" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/45a01f01-a495-4d87-bf44-fd5a59f3b79b">

# Result

The result below uses: 
* FEATURE_COLUMNS = ['Close','Open','High','Low','Adj Close', 'Volume']
* K_DAYS = 3
* N_STEPS = 50

<img width="1439" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b8a24152-85b6-4176-ac65-48777d4272a9">
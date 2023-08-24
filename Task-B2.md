# Function to load and process a dataset with multiple features

For the loading data purpose and a clear layout of my code, I created a new file called functions.py to store the functions that need to be used for training and testing the model. In this task, we will talk about the load_data function.

## Specify the start and end date

<img width="1010" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/793be875-a1ea-44f5-9e1a-38504c136d05">

To make the function more reusable, I add the start_date and end_date as the parameters.

<img width="642" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/4a6268c5-f24d-4f6b-a4e2-20344afa92ae">

They are then used to load the data from finance.

This is an example:

<img width="345" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/624de55c-7f23-4fe5-9583-034056ff79c4">

## Dealing with NaN issue

To deal with NaN issue, this single line of code can solve it:

<img width="208" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/498ce1b7-d599-41eb-8af1-05e892a57ead">


##  Different methods to split the data into train/test data

![image](https://github.com/nglinhbao/fintech101/assets/110576552/c42eec1a-d2b3-4268-b7b7-b3c0daec2f1c)

Users have 2 options for splitting the data:
* Split by date

`train_samples = int((1 - test_size) * len(X))`

This line calculates the number of samples that should be used for training the machine learning model. In general, this code is responsible for splitting your dataset into training and testing sets based on the specified test_size, where train_samples samples are used for training the model, and the remaining samples are used for testing. There is also shuffle option if the user wants to.

* Split randomly

`result["X_train"], result["X_test"], result["y_train"], result["y_test"] = train_test_split(X, y,test_size=test_size,shuffle=shuffle)`

This line split the dataset randomly. It also has the option to shuffle.

## Store downloaded data

The users have option to store the data, which will be handled in store_data function

![image](https://github.com/nglinhbao/fintech101/assets/110576552/c265803e-d90c-4a7f-8fa9-87595dfd8a3d)

![image](https://github.com/nglinhbao/fintech101/assets/110576552/28a3fa74-75fb-4c1d-b591-38e01be9e9e9)

These lines of code will create those folders if they do not exist

![image](https://github.com/nglinhbao/fintech101/assets/110576552/aed59ff8-b0ef-47d3-859a-157e9f28418f)

The code then save the filename to data folder, which uses the name of ticker and the current date.

##  Scale your feature columns and store the scalers 

![image](https://github.com/nglinhbao/fintech101/assets/110576552/77fa900f-6675-41d1-a829-59080eda8dde)

The first 2 lines check if the featuerd columns exist in the dataset columns.

If the user chooses to scale the data, the code will:

* `df[column].values` extracts the values in the current column as a numpy array.
* `np.expand_dims(..., axis=1)` reshapes the 1D array into a 2D array with a single column. The fit_transform method expects a 2D array, so this step is necessary.
* `scaler.fit_transform(...)` scales the data using the Min-Max scaling method. After scaling, the data will have values in the range [0, 1].
* The scaled data is then assigned back to the corresponding column in the original DataFrame df.

Finally, the column_scaler dictionary, which contains all the Min-Max scaling transformers for each column, is added to the result dictionary.

## Less straightforward code

### Preparing data for model training

![image](https://github.com/nglinhbao/fintech101/assets/110576552/e7e5d3c6-dd84-469a-9de4-e8a57d6e47ea)

`last_sequence = np.array(df[feature_columns].tail(lookup_step))`

This line extracts the last lookup_step rows from the DataFrame df for the columns specified in feature_columns.

`sequence_data = [] and sequences = deque(maxlen=n_steps)`

These lines initialize an empty list sequence_data to store sequences of data that will be used for training the model, and a deque (double-ended queue) called sequences with a maximum length of n_steps.

`for entry, target in zip(df[feature_columns + ["Date"]].values, df['future'].values)`

This loop iterates through the rows of the DataFrame df. For each row, it extracts the features specified in feature_columns and the corresponding target value from the "future" column

The resulting last_sequence is a numpy array containing the data needed for the final prediction step.

X and y arrays will get the corresponding sequence and target of the sequence_data. They then be converted into numpy array.

### Data processing and preparation, especially in the context of working with time-series data

![image](https://github.com/nglinhbao/fintech101/assets/110576552/8ab12c21-6745-4d27-b096-17d72579999d)

The first line gets the date from result["X_test"]. The result["test_df"] is then created to get the data from the corresponding dates. IN the third line, the duplicated dates in the testing dataframe is removed.

The last 2 lines remove the dates from the training/testing sets & convert to float32.

 
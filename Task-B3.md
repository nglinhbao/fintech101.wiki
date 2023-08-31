# Data processing 2

For clarification, the main code has been moved to main folder.

For this assignment, I use Bokeh library to visualize the dataframe. As an example, I set trading_days of 3.

<img width="317" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/96b1cb15-be73-425b-b006-f07289307928">

## Processing data and rolling window for trading days

In order to calculate the average values of trading-days consecutive days, there is `rolling` function in Numpy that supports this

![image](https://github.com/nglinhbao/fintech101/assets/110576552/722ff8f6-6642-4c7c-a651-ffbf022a7ab9)

Printing out df:

<img width="633" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/cc4e4e02-fed5-427d-a85f-a948e46c727d">

However, the result this function still includes the redundant rows that are between the gaps of n trading days. 

At first, I tried implementing `step` parameter into `rolling`. However, it includes the first date and rolls from that date, which is not what we wish for.

<img width="630" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/3106577f-dce8-41d9-b530-c859992191df">

Printing out df:

<img width="633" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/39dd2307-e1ad-4d51-8d7a-65df93798012">

Therefore, I created `delete_gaps` function to solve this.

<img width="360" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/16211a09-0359-4974-881a-529db0d44e4b">

Printing out df:

<img width="636" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/cef6341e-027a-4bb1-bc2c-b6642f5efe99">

If the users don't want to have this option, they can set the parameter of trading_days to 1, so the code will implement each row of the dataframe.

We also need to create the Median column to display the boxplot chart. This function will calculate the mean of High, Low, Open and Close columns.

<img width="537" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/2773ea0e-cd16-45de-adfc-0a81e1ad9e41">

To implement the dataframe into the Bokeh charts, we need to use `ColumnDataSource`. This object will be used for the source of the whiskers

<img width="279" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/24a85255-8cab-4a25-85a3-d9bfe44e3cae">

We then create inc_souce and dec_source to seperate the increasing and decreasing stocks. This object will be used for the vbars that have color of green or red.

<img width="504" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/e4fbc542-5a31-4c5f-afb5-50db56edead5">

## Hover tooltip box

To make the charts more interactive, I implement the hovering box tool.

First of all, we need to create a HoverTool object and specify what elements include in it.

<img width="690" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/a4b5ece4-5185-4b42-9c7d-9f60d381d1c2">

This hover function will then be add into the candlestick and boxplot charts.

<img width="190" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8d809bf1-499d-44ff-b4ef-ef865fca4147">

<img width="194" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/8240a633-d002-40de-9785-8c9faa610809">

## Candlestick chart

First, we create a figure object for the chart.

<img width="849" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/38bb6a56-3b8a-43e4-81a4-49c698aaf253">

After that, we need to add the whiskers and the candles into the chart. In the code, I created 2 vbars, because there are 2 types of candles: decreasing (red) and increasing (blue). We then add the hover function into the chart.

<img width="836" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/647028d3-6fbc-4df8-8b46-0e949778833b">

## Boxplot chart

Boxplot is similar to candlestick chart. The big difference is we need to create 2 vbars for each box, because a box has q1, q2, q3 and median values.

<img width="975" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/057b1e70-0010-4fce-bfbd-97fbf35df46c">

## Show the charts

Finally, we use show function to draw the charts.

<img width="215" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b1affbc3-b6af-4066-86b4-d6d94a4a7534">

Final visulization:

![image](https://github.com/nglinhbao/fintech101/assets/110576552/6d5593ec-4287-40bc-8d7a-fbf068688eff)

For a clearer visulization, I limit the date range from 2015-01-01 to 2015-03-01.

<img width="503" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/5ed18fee-3f7f-4a93-86d8-679da36add07">

![image](https://github.com/nglinhbao/fintech101/assets/110576552/4a385402-d233-40a9-8815-6971905fb42e)

Hovering function:

![image](https://github.com/nglinhbao/fintech101/assets/110576552/a2f1d5ee-5082-4010-ab85-b926c4681012)

![image](https://github.com/nglinhbao/fintech101/assets/110576552/0a40d8f6-63f7-46e8-bd45-2abb93f4a58a)


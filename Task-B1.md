This page will contain what I did for task B1.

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

At the very top, we import the libraries needed.

<img width="565" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/b4dc8024-6ce7-4563-9cd0-c23f9f5c8eb2">

## Load data

<img width="631" alt="image" src="https://github.com/nglinhbao/fintech101/assets/110576552/59829c05-1280-4107-9d46-ec9ca06b6cda">

At this stage, the program load the data of Tesla from "yahoo" data source and use the data from '2015-01-01' to '2020-01-01' to train the model. The data will be loaded to "data" variable

## Prepare data

The data is then be processed.


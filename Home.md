Welcome to the machinelearning wiki!

**Python Machine Learning Tutorial (Data Science)**

https://www.youtube.com/watch?v=7eh4d6sabA0

1. Import the Data - From this data only we are going to solve the problem.

2. Clean the data - We need to convert some String data to numeric data example: Cat / dog to 1 /0, remove duplicate data.

3. Split the data into 2 parts one for training the model and the other to test the model. Example: If we have 100% of data which has cats /dogs then
among which we will use 80% of data for training and other 20% for testing.

4. Create a model - select an algorithm to analyze data, algorithm include decision trees and neural n/w each its advantages and flaws interms
of accuracy and performance. Also each algorithm is used for specific purpose. 
We don't need to create these algorithms ourselves as there are libraries which provides these algorithms like scikit learn, pandas etc.
so in this step we will create a model with an algorithm.

5. Train the model - We feed the training data and our model will look for the patterns from the data.

6. Make Predictions -  Predictions are not always accurate

7. Evaluate and improve - We will evaluate the predictions and improve the accuracy, we may select some other algorithm and check whether this 
provides better accuracy? or fine tune the parameters used for the model we will modify the parameter to improve the accuracy.


## Libraries

Numpy - Provides multi dimensional array. NumPy library is an important foundational tool for studying Machine Learning. Many of its functions are very useful for performing any **mathematical or scientific calculation**. As it is known that **mathematics **is the foundation of machine learning, most of the **mathematical **
**tasks can be performed using NumPy.**

https://medium.com/mlpoint/numpy-for-machine-learning-211a3e58b574

Pandas - Data analysis library which introduces a concept of data frame. dataframe is a 2 D datastructure similar to excel sheet, we have
rows, columns 

Matplotlib - 2D plotting library used to create graphs and plots. 

Scikit learn - provides algorithms for machine learning like decision trees, neural networks and so on. 


### Starting Jupyter

From Windows Start -> Select **Juypter Notebook** - this opens juypter notebook - select Desktop and Python and start coding
- In Juypter notebook change  untitled to program name.

### Importing DataSet into Juypter

Download the dataset from www.kaggle.com - login using google account  - search for 'video game sales' and press download from below url.

https://www.kaggle.com/gregorut/videogamesales

Drag the vgsales.csv from the zip file into Desktop folder 

Now in Jupyter notebook type the below to import the vgsales.csv and  display it in the screen 

import pandas as pd
df = pd.read_csv('vgsales.csv')
df

### To see the number of records and columns in vgsales.csv 

import pandas as pd
df = pd.read_csv('vgsales.csv')
df.shape

### Describe shows us count of values in each column,mean, average etc. null column we may need to remove or put some value depending on algorithm.

import pandas as pd
df = pd.read_csv('vgsales.csv')
df.describe()


### values to see the data in array format

import pandas as pd
df = pd.read_csv('vgsales.csv')
df.values

### Juypter Shortcuts

Press ESC  in Juypter, if it shows BLUE then you are in command mode.

In command mode Press 'h' which shows keyboard shortcuts - 

.tab   - pressing  . and tab shows up all the functions present 

shift - tab - shows you the method and its parameter. 

CTRL /   -  Comments the line.
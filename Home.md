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

DELTE CELL - ESC and go to command mode and press  dd.

# Build a model for music recommendation

import pandas as pd
from sklearn.tree import DecisionTreeClassifier

music_data = pd.read_csv('music.csv')
X=music_data.drop(columns=['genre'])
y=music_data['genre']

model = DecisionTreeClassifier()
model.fit(X,y)

predictions=model.predict([[21,1],[22,0]])

predictions


# Instead of providing sample data like above we are going to provide a training and a testing data set
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

import pandas as pd
from sklearn.tree import DecisionTreeClassifier

music_data = pd.read_csv('music.csv')
X=music_data.drop(columns=['genre'])
y=music_data['genre']
X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2)

# X_train, X_test --  Input data for training and testing
# y_train, y_test  --  Output data for training and testing


model = DecisionTreeClassifier()
model.fit(X_train, y_train)  # Pass only training dataset

predictions=model.predict(X_test) # Passing input values for testing

score=accuracy_score(y_test, predictions) # ouput testing data and actual predictions made by our algorithm Accuracy score 1 == 100% 
score

### Persit and load model

Training the model each time is very time consuming so we train a model and persist it in a file and next time
we can straight away build a model out of the persisted file instead of retraining it.

import pandas as pd
from sklearn.tree import DecisionTreeClassifier
import joblib

#Import dataset
#music_data = pd.read_csv('music.csv')

#Create input set
#X = music_data.drop(columns=['genre'])

#Create output set
#y = music_data['genre']

#Create a model
#model = DecisionTreeClassifier()

#Train it
#model.fit(X,y)

#To Perisist
#joblib.dump(model, 'music-recommender.job')

#Load persisted model

model=joblib.load('music-recommender.job')

predictions = model.predict([[21,1]])

#class_names = label present in output
tree.export_graphviz(model, out_file='music-recommender.dot',feature_names=['age','gender'],
                                                         class_names=sorted(y.unique()),
                                                         label='all', rounded=True,filled=True)


#Open the file in VSCODE - Load the Extension -> Graphviz (dot) language support for Visual Studio Code 

----------------------------------






----------------------------------

Hi Maheshwaran,

As discussed Vidyasekaran’s laptop serial number is not populating in SX to raise surrender request. 

As suggested, he is visiting office to submit his Laptop. Please help and close the request in system.

Regards
Sonia Singh
+91-9811709987

Learn More: https://www.hcltech.com/digital-analytics-services

 

From: Vidyasekaran Duvarakan <vidyasekaran.duvar@hcl.com> 
Sent: Friday, November 12, 2021 12:10 PM
To: Kamalraj Krishnamoorthy <kamalraj.krish@hcl.com>; Maheshwaran S [External] <maheshwaran.s@hcl.com>
Cc: Sonia Singh <sonia_s@hcl.com>; Vivek Jain, HCLT Noida, EMEA <Vivek_J@hcl.com>
Subject: unable to raise a request for laptop surrender

Classification: Internal

Hi Kamal/Maheshwaran,

am unable to raise a request to surrender my laptop as the laptop serial number is not auto populating. 

I checked Asset management and see different serial number showing up – Serial number present in my laptop is : 5CG132O1QC

Shared both the screen shots below. 

Please help fix this so that I can go ahead raise request for laptop surrender.

Thanks and Regards,
Vidyasekaran.D
9597329635

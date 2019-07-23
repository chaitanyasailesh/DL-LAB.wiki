                                    DEEP LEARNING LAB
Team member 1:Chaitanya Sailesh Tondepu

class Id: 40

Team Member 2: Sai Krishna Teja Kunisetty

class Id: 17
Team Member 3: Raziuddin Ahamed

class Id: 34

1.
Implementing Linear Regression
Dataset used: crimedata.csv

Contains 500+ records with 14 columns

First 13 columns are taken as features and last column 'medv' as target.

A Keras Sequential model is created with following features and it is evaluated.

train data: 70% & test data: 30%

3 layers with activation functions: 'tanh', 'relu', 'relu'

optimizer: SGD()

learning rate: 0.1

epochs: 25
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-1.png)


1a.
Plots for Loss and MAE are visualised on the Tensorboard.
Training
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-2.png)
Validation
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-3.png)

1b.
i. when learning rate is changed from 0.1 to 0.01
Loss increases slightly and accuracy decreases slightly.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-4.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-5.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-6.png)

ii. when batch size is changed from 256 to 64
Accuracy increases and loss decreases.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-7.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-8.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-9.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-10.png)


iii. when optimizer is changed Adam to SGD
Loss increases and Accuracy decreases.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-11.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-12.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-13.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-14.png)
iv. when activation function is changed 'tanh' to 'sigmoid'
Accuracy increases and loss decreases.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-15.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-16.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-17.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-18.png)


2.
**Implementing Logistic regression **

Dataset used: heart.csv

Contains 300+ records with 14 columns

First 13 columns are taken as features and last column 'target' as target.

2a.

Data is normalized in the range of [0,1] before fed into the model.

Then it is converted to categorical values.

A Keras Sequential model is created with following features to implement Logistic regresion and it is evaluated.

train data: 75% & test data: 25%

4 layers with activation functions: 'relu', 'tanh', 'relu', 'softmax'

optimizer: Adam()

learning rate: 0.01

epochs: 100
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-1.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-2.png)

2b.

Plots for Loss and Accuracy are displayed on Tensorboard
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-3.png)


2c.

Changing 3 hyper parameters and observing the accuracy

i. when activation function is changed from 'softmax' to 'sigmoid'

**Accuracy decreases **and loss increases.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-4.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-5.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-6.png)

ii.when epochs are decreased from 100 to 50
Accuracy decreases and loss increases.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-7.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-8.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-9.png)

iii. when optimizer is changed from Adam to SGD
Accurcacy decreases and loss increases.

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-10.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-11.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-12.png)
3.

Build a CNN model to implement text classification

Dataset used:- spam dataset

two fields in the dataset :- category and message
message is the text and category is the target column and then data preprocessing is done
A CNN model is then created with 3 layers.
activation functions: 'relu', 'relu', 'sigmoid'
optimiser:-RMSprop
batch size:-40
epochs:-8
Model is evaluated for accuracy and is saved finally.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/3-1.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/3-2.png)

4.Build a LSTM model to implement text classification
Dataset used:- spam dataset
two fields in the dataset :- category and message
message is the text and category is the target column and then data preprocessing is done
optimiser:-adam
Model is evaluated for accuracy and is saved finally.

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/4-1.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/4-2.png)

5. CNN is better model than LSTM to obtain better accuracy for text classification with almost same features (learning rate, epochs, batch size).

6.Build a CNN model to implement Image classification

Dataset : 10-monkey-species.zip

dataset is unzipped initially into training.zip and validation.zip and finally into images.
Loaded into a dataframe after preprocessing.

Monkey labels are mapped to individual values.

All the images are grouped according to labels and stored in a dictionary.

Then a model is created by adding a layer with 'softmax' activation function and with 10 hidden layers.

batch size: 8

classes: 10

optimizer: RMSProp()

epochs: 100

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-1.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-2.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-3.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-4.png)




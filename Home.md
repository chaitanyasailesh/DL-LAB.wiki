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
img1:-
img2:-

1a.
Plots for Loss and MAE are visualised on the Tensorboard.
img3:-
img4:-

1b.
i. when learning rate is changed from 0.1 to 0.01
Loss increases slightly and accuracy decreases slightly.
img5:-
img6:-
img7:-

ii. when batch size is changed from 256 to 64
Accuracy increases and loss decreases.
img8:-
img9:-
img10:-

iii. when optimizer is changed Adam to SGD
Loss increases and Accuracy decreases.
img11:-
img12:-
img13:-
iv. when activation function is changed 'tanh' to 'sigmoid'
Accuracy increases and loss decreases.
img14:-
img15:-
img16:-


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
images:-

2b.

Plots for Loss and Accuracy are displayed on Tensorboard

img:-
2c.

Changing 3 hyper parameters and observing the accuracy

i. when activation function is changed from 'softmax' to 'sigmoid'

**Accuracy decreases **and loss increases.
img

ii.when epochs are decreased from 100 to 50
Accuracy decreases and loss increases.
img:-

iii. when optimizer is changed from Adam to SGD
Accurcacy decreases and loss increases.



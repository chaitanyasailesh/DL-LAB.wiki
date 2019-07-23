                                    DEEP LEARNING LAB
Team 7
member 1:-Chaitanya Sailesh Tondepu

 Id:- 40

member 2:- Sai Krishna Teja Kunisetty

 Id:- 17
member 3:- Raziuddin Ahamed

 Id:- 34

1.
we have Implemented Linear Regression using california dataset

In this we used the target variable as a dependent variable with the other independent variables that are available in the data that we took.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1.png)
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-1.png)


1 a)
Loss and Accuracy graphs:-
Training
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-2.png)
Validation
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-3.png)

1 b)
i) learning rate is changed to 0.01
there is minute increase in loss and accuracy is almost same.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-4.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-5.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-6.png)

ii) Batch size is changed to 256
     due to this there is increase in accuracy and decrease in loss
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-7.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-8.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-9.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-10.png)


iii) SGD optimizer is used here
 increase in loss and  decrease in accuracy.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-11.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-12.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-13.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-14.png)
iv) when the sigmoid activation function is used, there is increase in accuracy and decrease in loss.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-15.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-16.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-17.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/1-18.png)


2.
Here in logistic regression the dependent target variable we choose is to be binary which may be either 0 or 1. 
The dependent binary variable we use is to be related with other independent variables.


![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-1.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-2.png)

2b)

loss and accuracy graphs for training and validation 
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-3.png)


2c)



(i) Activation function updated to sigmoid

we observe decrease in accuracy and increase in loss.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-4.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-5.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-6.png)

(ii) epochs lowered to 50 then
we observe decrease in accuracy and increase in loss.
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-7.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-8.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-9.png)

(iii) optimizer updated to SGD then loss increases and the accuracy is decreased.


![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-10.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-11.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/2-12.png)

(3)Convolutional Neural Network model:-
Here we used spam dataset
Convolutional Neural Network is an artificial one which don’t form a cycle between the nodes connections. In this network the research revealed that they had a receptive field in the cortex of the neurons.
 Here we used the spam data set . Here we used padding and label encoder. Label encoder changes the data from the csv file to the machine understandable language

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/3-1.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/3-2(final).png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/3-3.png)


(4)
Long short term memory(LSTM):-
 It is an artificial form of RNN. The important aspect of Long short term memory is cell state. LSTM can’t add or delete information to the cell state, it can be done by the gates which are regulated carefully.
Here we used  lstm_out in the program which is used for the changing of vector sequence into single size of vector

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/4-1.png)

![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/4-2.png)

(5) CNN model is better for text classification when compared to LSTM since we got slightly better accuracy (98.2) for CNN where as LSTM has an accuracy of (98.1) when we took epoch size as 6 and batch size as 256 .

(6) CNN’s are used here for their better accuracy.
In Image classification for the CNN model the important phase is the acceptance of the image which we entered and the following class definitions.
Immediately pooling layer is used for the reduction of parameters therefore computations reduced
![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6th.png)
  ![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-2.png)
  ![](https://github.com/chaitanyasailesh/DL-LAB/blob/master/lab2/documentation/6-3.png)
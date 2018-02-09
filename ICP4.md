Confusion Matrix Case Study
We have a test dataset of 10 records with expected outcomes and a set of predictions. Calculate the Confusion Matrix for the below data(using code).

The orignal input data:
![orignal input data](https://github.com/kaifengcai/big-data/blob/master/ICP4/inputdata.png?raw=true)

I set the man as 1.0, and woman as 0.0:
![Input data ](https://github.com/kaifengcai/big-data/blob/master/ICP4/DATA.png?raw=true)
[input data](https://github.com/kaifengcai/big-data/blob/master/ICP4/data.txt)

The main code:
![main code](https://github.com/kaifengcai/big-data/blob/master/ICP4/main_code.png?raw=true)
[https://github.com/kaifengcai/big-data/blob/master/ICP4/jinm.scala](main code)

My confusion matrix:
![confusion matrix](https://github.com/kaifengcai/big-data/blob/master/ICP4/confusion_matric.png?raw=true)

My computing result from confusion matrix:
Accuracy:(TP+TN)/total 
Misclassification Rate:(FP+FN)/total
True Positive Rate: TP/actual
False Positive Rate: FP/actual
Specificity: TN/actual 
Precision: TP/predicted
Prevalence:actual yes/total
![result in code](https://github.com/kaifengcai/big-data/blob/master/ICP4/result.png?raw=true)
![result _label](https://github.com/kaifengcai/big-data/blob/master/ICP4/result_label.png?raw=true)

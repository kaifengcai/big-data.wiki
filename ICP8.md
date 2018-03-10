Write a TensorFlow program for the following Task. 
Implement SoftMax Classification for MNIST Dataset and report its accuracy. 
Show the tensor board for the task.
Include the following in your wiki page -Compare the Logistic and Softmax Regression.\Explain placeholders and feed_dict.

The code for training part：
![training ](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/train_code.png?raw=true)
[training](https://github.com/kaifengcai/big-data/blob/master/ICP8/MNIST_SOFTMAX/mnist_train.py)
For the new version of tensorflow, I need to change the variable name of tf.get_collection to "variable2" also in test code. I also print the loss for every training step.
![a part of loss result](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/training_loss.png?raw=true) 

The code for the test part:
![test](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/test_code.png?raw=true)
[test](https://github.com/kaifengcai/big-data/blob/master/ICP8/MNIST_SOFTMAX/mnist_test.py)

The accuracy:
![accuracy](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/test_result.png?raw=true)

Show the tensorboard for the task:
![function](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/tensorboard_funtion.png?raw=true)
![tensorboard](https://github.com/kaifengcai/big-data/blob/master/ICP8/screen_shot/tensorboard.png?raw=true)

Compare the Logistic and Softmax Regression:

Logistic regression is a binary classifier. Softmax regression is a multi-class classifier. The number of output layers in softmax regression is equal to the number of the class you want to predict.

Explain the Placeholders and feed_dict:

A placeholder is simply a variable that we will assign data to at a later date. It allows us to create our operations and build our computation graph, without needing the data. In TensorFlow terminology, we then feed data into the graph through these placeholders.

Feeding is a mechanism in the TensorFlow Session API that allows you to substitute different values for one or more tensors at runtime. The feed_dict argument to tf.Session.run is a dictionary that maps tf.Tensor objects to numpy arrays (and some other types), which will be used as the values of those tensors in the execution of a step.



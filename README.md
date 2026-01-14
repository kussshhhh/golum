# golum 

golum is basically a minimal ml library in golang.

why do we need an ml library? 

so that we dont have to implement data structures and operations/algos again and again when we train models :D 

scope of golum 

- tensor operations 
    - creation: new() , zeros() , ones() , randn() 
    - math ops: add() , sub() , mul() , div() , matmul()
    - shape ops: reshape() , transpose() , slice()
    - reductions: sum() , mean() , max()
    - indexing: at() , set()
- automatic differentiation
    - Add, Sub, Mul, Div
    - MatMul , Transpose 
    - Pow, Exp, Log
    - ReLU, Sigmoid, Tanh
    - Sum, Mean (with axis support)
    - Reshape
- nn layers 
    - linear: fully connected layer 
    - relu: relu activation 
    - sigmoid: sigmoid activation
    - tanh: tanh activation  
    - dropout: dropout regularization
    - batchnormid: batch normalization 
    - sequential: chain layers together 
- loss functions 
    - mseloss: mean squared error (regression)
    - crossentropyloss: cross entropy (classification, includes softmax)
- optimizers 
    - sgd : stochastic gradient descent 
    - sgd with momentum 
    - adam : adaptive moment estimation 

- utilities 
    - model save/load : model.save() , nn.load()
    - random seed 
    - weight initialization .... etc 

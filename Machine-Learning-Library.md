# Machine Learning Library - SciKit-Learn
The machine learning for this extension uses [Conda](https://conda.io/docs/), a Python package manager similar to PyPI or PIP. This code can be found in master/learning/learning_model.py
The machine learning library specifically uses the Python libraries NumPy, SciPy, MatPlotLib, and SciKit-Learn.
## SciKit-Learn
SciKit-Learn is the machine learning library used for predicting the tissue type based on a point's RGB values. The primary packages used are MLP Classifier, preprocessing and train_test_split.
### MLP Classifier
The MLP Classifier is a part of a neural network toolkit within SciKit-Learn. This package runs a 3 layer multi-layer perceptron with 9 nodes at each layer with quasi-Newtonian optimization methods as an activation function (Limited BFGS) to perform tissue classification.
### Preprocessing
Preprocessing is used to normalize the data. This puts RGB values relative to each other.  This substantially improves the results of the neural network.
### Train Test Split
This splits the dataset (passed in as class labels and data) into a 60/40 data split (60% training, 40% testing) with a random distribution across the dataset.
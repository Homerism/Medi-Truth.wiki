
### Algorithm()
This function uses the machine learning algorithm to process claims and deliver a true false verdict. It loads the claim dataset to a data frame and processes any duplicates, null values or non-alphanumeric symbols. The text data is then converted to numerical data and that data is split into training and testing sets. The training set is used in the passive aggressive classifier to train the model. 

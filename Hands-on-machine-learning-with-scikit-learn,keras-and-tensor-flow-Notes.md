# chapter 1

Data Mining: Applying ML techniques to dig into large amounts of data helps to discover data patterns that were not apparent immedietly.

Machine Learning is great for
1. Problems for which existing solutions take a lot of fine tuning or long list of rules. 1 single ML algorithm can adapt to changes easily without much code changes.
2. Complex problems for which traditinal approach wont yeild good results. The ML algorithms can come with a solution
3. Fluctuation environments - ML algorithms can adapt to changing environments easily.
4. Getting insights about complex problems and large amounts of data.

Types of machine learning systems:
There are many types of machine learning systems based on the following criteria
1. Whether the model is trained by human intervention(supervised,unsupervised,semi-supervised,reinforncement learning techniques)
2. Whether or not they can learn on the fly(online versus batch learning)
3. Whether they work by simply comparing new data points to known data points, or instead by detecting patterns in the training data and building a predictive model, much like scientists do (instance-based versus model-based learning)

These criterias can be combined in any order and can be used to solve a problem.

ML algorithms can be categorised based on the amount and type of supervision they get while training the model. Based on this, they are categorised into the following
1. Supervised learning
2. Unsupervised learning
3. semi supervised learning
4. Reinforcement learning

SUPERVISED LEARNING:
Here, while training the model, the model is fed with desired values also which are called as labels.
- In classification model, typical ex is spam filter identification model. While training the model, it will be fed with a set of features(emails) and model has to classify if email is a spam/ham.
- In prediction models, during training the models will be fed with features as well as labels and based on this, the model would predict the next value. These type of models are called regression models and examples are predicting the price of a car or house. To predict the price of a car, model is fed with set of features(speed of car, engine capacity etc )along with its price using which the model would predict the future price.

Supervised learning models exs - k-Nearest neighbours,linear regression, logistic regression,decision tree and random forest,neural networks.

Difference between Attribute and feature:
In Ml, an attribute is a data type like for example mileage.
Feature is attribute plus its value like mileage=30

UNSUPERVISED LEARNING:
Here there are no lables while training the model. The model has to learn on its own without any teacher.
SEMISUPERVISED LEARNING:
Since labeling data is usually time-consuming and costly, you will often have plenty of unlabeled instances, and few labeled instances. Some algorithms can deal with data that’s partially labeled. This is called semisupervised learning.
REINFORCEMENT LEARNING:
The learning system, called an agent in this context, can observe the environment, select and perform actions, and get rewards in return (or penalties in the form of negative rewards). It must then learn by itself what is the best strategy, called a policy, to get the most reward over time. A policy defines what action the agent should choose when it is in a given situation.
BATCH TRAINING"
In batch learning, the system is incapable of learning incrementally: it must be trained using all the available data. This will generally take a lot of time and computing resources, so it is typically done offline. First the system is trained, and then it is launched into production and runs without learning anymore; it just applies what it has learned. This is called offline learning.
If trainning is required, then model is trained seperately, and is build and deployed so that the new version is replaced with the older version.
ONLINE LEARNING:
In online learning, you train the system incrementally by feeding it data instances sequentially, either individually or in small groups called mini-batches. Each learning step is fast and cheap, so the system can learn about new data on the fly, as it arrives.Online learning is great for systems that receive data as a continuous flow (e.g., stock prices) and need to adapt to change rapidly or autonomously.
Online learning algorithms can also be used to train systems on huge datasets that cannot fit in one machine’s main memory (this is called out-of-core learning). The algorithm loads part of the data, runs a training step on that data, and repeats the process until it has run on all of the data.
One important parameter of online learning systems is how fast they should adapt to changing data: this is called the learning rate. If you set a high learning rate, then your system will rapidly adapt to new data, but it will also tend to quickly forget the old data (you don’t want a spam filter to flag only the latest kinds of spam it was shown). Conversely, if you set a low learning rate, the system will have more inertia; that is, it will learn more slowly, but it will also be less sensitive to noise in the new data or to sequences of nonrepresentative data points (outliers).
A big challenge with online learning is that if bad data is fed to the system, the system’s performance will gradually decline. If it’s a live system, your clients will notice. For example, bad data could come from a malfunctioning sensor on a robot, or from someone spamming a search engine to try to rank high in search results. To reduce this risk, you need to monitor your system closely and promptly switch learning off (and possibly revert to a previously working state) if you detect a drop in performance. You may also want to monitor the input data and react to abnormal data (e.g., using an anomaly detection algorithm).

### CHALLENGES OF MACHINE LEARNING
The main reason for not getting desired results for a model is either the algorithm is not right or you dont have the right data. Mostly having the right data is the complex problem that choosing an algorithm.

### What is feature engineering?
The critical part of success of machine learning algorithm is coming up with relevant number of good features to train on. This process is called feature engineering and is dependent on the following:
1. Feature selection (selecting the relevant features to train among the existing features)
2. Feature extraction (combining existing features to come up with a new one)
3. Creating new features by combining/extracting existing features.

### What is overfitting?
AS humans we tend to overgenaralize things ie. for example if a taxi rips you off then you are tempted to say that all taxi drivers are thieves. Machines can also fall into the same trap if we are not careful. In machine learning this is called overfitting. It means the algorithm works well with training data but it does not generalize well.

### Testing and validating model
The only way to test the model with new data set is to actually run the model with new data set and compare the results. But its risky to do this after pushing the model to production as users might complain about poor performance. Instead you split the data into 2 sets namely
* training set
* test set 
So you train the model using the training set and test the model for new cases using test set. Then you compare the results of test set predicted values and find the error rate. The error rate on new set is called genaralisation error or out-of-sample error and it helps you to evaluate the performance of your model on new cases.This value tells how well your model will perform on cases it has never seen before.
If the training error is low ie your model makes few mistakes on training set but generalisation error is high then your model is overfitting the training data.

## Chapter 2
### Pipeline
A sequence of data processing components is called a data pipeline. Pipelines are very common in Machine Learning systems, since there is a lot of data to manipulate and many data transformations to apply.

Components typically run asynchronously. Each component pulls in a large amount of data, processes it, and spits out the result in another data store. Then, some time later, the next component in the pipeline pulls this data and spits out its own output. Each component is fairly self-contained: the interface between components is simply the data store. This makes the system simple to grasp (with the help of a data flow graph), and different teams can focus on different components. Moreover, if a component breaks down, the downstream components can often continue to run normally (at least for a while) by just using the last output from the broken component. This makes the architecture quite robust.

On the other hand, a broken component can go unnoticed for some time if proper monitoring is not implemented. The data gets stale and the overall system’s performance drops.

Created virtual env for handlson-ml exercises under ~/work/stretch/handson-ml2-master.
Command to activate python3 virtual env - source ml_handson_env/bin/activate
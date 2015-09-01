## Steps
* Use [Sander's Twitter Sentiment Corpus](http://www.sananalytics.com/lab/twitter-sentiment/) for batch training to get initial weights for [StreamingLogisitcRegressionWithSGD](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.classification.StreamingLogisticRegressionWithSGD)
* Use two models:
	- 1st pos/neg vs. rest whith answers if a tweet has sentiment at all
	- 2nd pos vs. neg
* Model evaluation
	- use grid search cross validation for finding best hyperparameters
* Preprocessing
	- should be a reusable component for preparing initial training data and tweets at runtime; contains:
		+ emoticon mapping
		+ TF-IDF transformation
		+ creation of linguistic features like POS tagging
		+ resulting feature vector is a union of TF-IDF vector and POS tagged values
                + Word2Vec

## Resources
* [Twitter Sentiment Corpus by Sanders Analytics](http://www.sananalytics.com/lab/twitter-sentiment/)
* [ML Pipelines in Spark](https://databricks.com/blog/2015/01/07/ml-pipelines-a-new-high-level-api-for-mllib.html)
* [StreamingLogisticRegression example (Spark repo on github)](https://github.com/apache/spark/blob/master/examples/src/main/scala/org/apache/spark/examples/mllib/StreamingLogisticRegression.scala)
* [StreamingLogisicRegressionSuite (Spark repo on github)](https://github.com/apache/spark/blob/master/mllib/src/test/scala/org/apache/spark/mllib/classification/StreamingLogisticRegressionSuite.scala)
* [Classifying documents using naive bayes on Apache Spark MLlib](https://chimpler.wordpress.com/2014/06/11/classifiying-documents-using-naive-bayes-on-apache-spark-mllib/)
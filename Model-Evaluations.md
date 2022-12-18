## Final Model Performance Metrics

* I used a 60-40 train-test split on the data by date, where the split occurred on date 2009-03-1.

### Support Vector Classifier
* Accuracy:  0.5345679012345679
* Precision:  0.5345679012345679
* Recall:  1.0
* F1 Score:  0.6967015285599356
* Matthew's correlation: 0.0

### Logistic Regression 
* Accuracy:  0.533179012345679
* Precision:  0.5442808150090781
* Recall:  0.7788683602771362
* F1 Score:  0.6407790048687804
* Matthew's correlation: 0.03513010410013458

### Naive Bayes Classifier
* Accuracy:  0.5246913580246914
* Precision:  0.5326308633582597
* Recall:  0.9047344110854504
* F1 Score:  0.670517757809157
* Matthew's correlation: -0.012201738427087027

### Random Forest Classifier
* Accuracy:  0.515895061728395
* Precision:  0.5396171553186334
* Recall:  0.6428983833718245
* F1 Score:  0.5867474641022262
* Matthew's correlation: 0.013406144366908972

## Conclusions

The support vector classifier performed the best. It had the highest accuracy at 53.46% and a high recall score, resulting in a higher F1 score as well. The Matthew's correlation coefficient came out to be 0, indicating that the model was about the same as an average random prediction. This makes sense, as the accuracy is just over 50% -- not much better than average. Unfortunately, this means that my model should not realistically be used to accurately predict the outcome of a baseball game. I suspect that I did not difference the correct features, as adding them to as predictors didn't really change anything in the outcomes of my models. However, I learned a lot from this class and this project, and hope to use the framework created here to hopefully build models with better features for alternative data sets (preferably data in which I am more invested than that of baseball. I unfortunately really struggled to find the passion to try novel feature calculations and combinations that may have yielded better features and thus performance). 





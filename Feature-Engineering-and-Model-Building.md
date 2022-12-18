# 52 Total Features
## 38 features as rolling 20 day statistics for both home and away teams
* AB_HR: at bats per home run; at bats divided by home runs
* BA – batting average
* HR_H: home runs per hit; home runs divided by total hits
* GO_AO: ground ball fly ball ratio; number of ground ball outs divided by number of fly ball outs
* OBP: on-base percentage; times reached base
* wOBA: weighted on-base average
* TB: total bases
* PA_SO: plate appearances per strikeout
* SLG: slugging percentage
* K9: strikeouts per 9 innings pitched
* WHIP: walks plus hits per inning pitched
* BB_K: walk-to-strikeout ratio
* TOB: times on base
* RDIFF: run differential
* HomeRun
* StrikeOut
* FieldError
* startingPitcher
* pitchesThrown
## 2 non-rolling "fun" features, one for each game
* Temperature
* Wind
## 12 differenced features based on brute force table following first run
* home_K9_StrikeOut_Diff
* away_K9_Strikeout_Diff
* home_OBP_WHIP_Diff
* away_OBP_WHIP_Diff
* away_TB_TOB_Diff
* home_TB_TOB_Diff
* home_wOBA_SLG_Diff
* away_wOBA_SLG_Diff
* away_HR_HomeRun_Diff
* home_HR_HomeRun_Diff
* home_OBP_wOBA_Diff
* away_OBP_wOBA_Diff

# Random Forest Ranking of all features listed above
Initial thoughts: 
* of the two "fun" features, temperature seems to rank upper middle while wind ranks pretty low.
* interesting that rolling home run ranks at the bottom for both home and away.

![image](https://user-images.githubusercontent.com/89935499/208269406-93e4cbfc-6861-4578-9353-f4b8f1c899b3.png)

## Correlation matrix of all features
![Screen Shot 2022-12-17 at 4 12 13 PM](https://user-images.githubusercontent.com/89935499/208271573-17e779d7-357b-4079-95b6-76d1cda00a92.png)


## Plots
### Violin plot of the predictor wind. 
I can see why it didn't perform well; there are several quite high outliers that don't provide any useful information to the model. I think wind doesn't perform as well as temperature because it can be considered a factor of temperature. Temperature as a whole can include information about the weather (freezing, raining, wind) whereas wind is just one component of that. I think the outliers didn't help, and I wonder if doing some additional preprocessing on this column would have yielded better performance as a predictor.
![Screen Shot 2022-12-17 at 3 51 43 PM](https://user-images.githubusercontent.com/89935499/208270553-fe6d0959-1217-4693-adf8-0ea1a0a56cdf.png)

### Unweighted mean of response plot for the predictor home team home run. This was the bottom ranked feature. 
I would have thought that this would have more predictive power, but perhaps it is because home runs are not as common. [This](https://baseballtrainingworld.com/what-percentage-of-hits-are-home-runs-in-the-mlb/) site approximates that around 12% of hits are home runs. Similarly, users on [this forum](https://forums.operationsports.com/forums/mlb-2k/202100-mlb-average-hits-per-game.html) estimate that there are about 9-10 hits per team per game (that seems like a low number, but I guess it makes sense. A lot of the pitches are in a game are not hit) and a little over 1 home run per game on average. So, there are definitely games that there are no home runs and I think this impacts its predictive power. As indicated on the plot, the red line does not appear to match the data very well at all. 
![Screen Shot 2022-12-17 at 3 52 13 PM](https://user-images.githubusercontent.com/89935499/208270619-40afa333-e505-4da4-80db-fc2835eea479.png)

### Histogram plot of predictor home walk-to-strikeout ratio (BB_K). This is the top ranked feature. 
This is likely the top ranked feature because the walk-to-strikeout ratio is a pretty important pitcher stat and a good pitcher(s) having a good night is fundamental to the team's success. 
![Screen Shot 2022-12-17 at 3 50 53 PM](https://user-images.githubusercontent.com/89935499/208270687-b638ab3f-4270-46ce-98ba-a967a91da5bd.png)

### Violin plot of predictor home pitches thrown. This was the second highest ranking predictor; the plot covers the spread of the data quite well.
My reasoning for why this is a good predictor is that by nature, it is kind of the inverse of the home run stat. There will be many pitches thrown by both teams in every game, and of course more pitches thrown likely indicates that the team doing the pitching is probably doing well because they are going through the lineup of the other team quickly.
![Screen Shot 2022-12-17 at 3 52 44 PM](https://user-images.githubusercontent.com/89935499/208270745-7d124c3c-2d7f-4923-88cc-53906e2abada.png)

## Model Building
The following four models were built to predict the categorical response: logistic regression, random forest classifier, support vector classifier, naive bayes classifier
### Performance metrics of all models after using all predictors in model
### Logistic Regression 
* Accuracy:  0.5317901234567901
* Precision:  0.5450922818791947
* Recall:  0.7502886836027713
* F1 Score:  0.6314382896015548
* Matthew's correlation: 0.03521139133362322

### Random Forest Classifier
* Accuracy:  0.5137345679012346
* Precision:  0.5373597517307234
* Recall:  0.6498267898383372
* F1 Score:  0.5882660394616491
* Matthew's correlation: 0.00756841938236941

### Support Vector Classifier
* Accuracy:  0.5345679012345679
* Precision:  0.5345679012345679
* Recall:  1.0
* F1 Score:  0.6967015285599356
* Matthew's correlation: 0.0

### Naive Bayes Classifier
* Accuracy:  0.524537037037037
* Precision:  0.5433552184740774
* Recall:  0.6928406466512702
* F1 Score:  0.6090597639893414
* Matthew's correlation: 0.025777499482763165

# Dropping Features
After examining highly correlated features, the following were dropped due to high correlation (>90%) with another feature and being the lower ranking feature of the pair: 
* away_WHIP_rolling
* home_WHIP_rolling
* away_HomeRun_rolling
* home_HomeRun_rolling
* away_WHIP_rolling
* home_WHIP_rolling
* home_Strikeout_rolling
* away_Strikeout_rolling
* home_OBP_WHIP_Diff
* away_OBP_WHIP_Diff
* away_TB_rolling
* home_TOB_rolling
* home_wOBA_rolling
* away_wOBA_rolling
* away_SLG_rolling
* home_K9_rolling
* away_GOAO_rolling
* away_K9_rolling
* home_SLG_rolling
* away_HR_H_rolling
* home_HR_H_rolling

This did not yield any improvement in the model performance, so I dropped features that were correlated with another feature > 82% and were the lower ranking feature of the pair: 
* home_OBP_rolling
* away_OBP_rolling
* home_HR_HomeRun_Diff
* away_TB_TOB_Diff
* home_TB_TOB_Diff
* away_HR_HomeRun_Diff
* home_wOBA_SLG_Diff
* away_wOBA_SLG_Diff
* home_startingPitcher_rolling (this feature probably doesn't make sense as a "rolling" stat anyway)
* away_startingPitcher_rolling (this feature probably doesn't make sense as a "rolling" stat anyway)

## Correlation matrix after dropping highly correlated features
![Screen Shot 2022-12-17 at 5 34 20 PM](https://user-images.githubusercontent.com/89935499/208276975-b20577d6-959d-4aba-8d7c-9e00c5a41c6e.png)

## Linear regression plot of two most highly correlated features after aforementioned predictor drops
![Screen Shot 2022-12-17 at 5 34 36 PM](https://user-images.githubusercontent.com/89935499/208277096-084e9d3a-8cf5-47b8-8972-1b3e95370ff1.png)











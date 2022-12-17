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
* accuracy around 52-53%.

![image](https://user-images.githubusercontent.com/89935499/208269406-93e4cbfc-6861-4578-9353-f4b8f1c899b3.png)

## Performance metrics of all models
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

This did not yield any improvement in the model performance, so I dropped features that were correlated with another feature > 85% and were the lower ranking feature of the pair: 
* home_OBP_rolling
* away_OBP_rolling
* home_HR_HomeRun_Diff
* away_TB_TOB_Diff
* home_TB_TOB_Diff
* away_HR_HomeRun_Diff
* home_wOBA_SLG_Diff
* away_wOBA_SLG_Diff
* home_startingPitcher_rolling
* away_startingPitcher_rolling










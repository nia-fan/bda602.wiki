## Overview

The data used in this project comes from the baseball database, which contains 30 tables containing data from 2007-2012, including everything from pregame betting odds for the game to team batting or pitching specific stats. The tables I used for this project are: 
* Game
* Team_batting_counts
* Pitcher_counts
* boxscore

Database was loaded into MariaDB, for which a connector was imported into Python in order to work with the database using python script.

## Data preparation

All rolling averages are calculated over a 20-day period. This was decided upon due to the somewhat streaky nature of baseball (that I am aware of; I am not a baseball expert, but this applies to most sports). I felt that 10 days might be too short of a period, but 20 might be better.

All baseball statistic calculations were completed with the help of [Wikipedia](https://en.wikipedia.org/wiki/Baseball_statistics) & [baseball-reference](https://www.baseball-reference.com/bullpen/Run_differential)

I first joined the game table and the team_batting_counts table and calculated the rolling averages for the following baseball batting stats: 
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

After this, I separated the features by home and away team. I joined the _game_ and _pitcher_counts_ tables to get pitcher information _(startingPitcher, pitchesThrown)_ and calculated the rolling average for the last 20 days. I separated the home and away team features for the pitcher stats, and created the final baseball stats table by joining the above batting and pitcher tables as well as the boxscore table. 
After the initial analysis, I added temperature and wind as features, along with some differenced predictors (to be detailed more later). 

Data cleaning notes: 
* When joining the _boxscore_ table to get temperature and wind information, there was a value in wind that was “indoors” instead of a numerical mph value like the others in that column, so I just dropped that row. 
* I also dropped any tied game scores, which was done in python.
* For some reason after calculating the rolling averages, I needed to convert all of the fields from decimal to double, otherwise I would get an error in python when it was time to plot the histogram. 

Tables in the baseball database (including new tables created with the predictors used in this project):


![Screen Shot 2022-12-16 at 2 59 24 PM](https://user-images.githubusercontent.com/89935499/208202586-07dbdfda-6f96-4ff6-88a8-00a2db3bb9c7.png)

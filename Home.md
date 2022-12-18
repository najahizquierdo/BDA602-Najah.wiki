# BDA-602 Machine Learning For Predicting Home Team Wins 
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/baseball_stats.jpg)
# The Project
Baseball relies heavily on statistical calculations in order to make predictions and improve performance. There are many determining factors in predicting the outcome of a game. This project aims to create new features based on statistical calculations within a given game, with these features we will determine what causes for a home team win. 
# **Data Preparation**
## **Data Source:** 
We utilized a historical database with over 30 tables. This included stats for games, batters, pitchers, stadiums, leagues, etc. 
## **SQL Prep:** 
In order to create my SQL tables I utilized were game, boxscore, pitcher_counts, and batter_counts. 
**My SQL tables consisted of:**
* **last100games:**  which holds the games within the last 100 days.
> * game_id
> * away and home team_id: both team’s ID numbers
> * local_date: the date of the game 
> * winner_home_or_away: ‘H’ or ‘A’ value determining the winner of the given game. 
* **away_stats_rolling and home_stats_rolling:** the stat calculations for each team which joins last100games to only allow for stats from the last 100 days. This table also includes batting and pitcher counts are joined by game_id and team_id
> * Game_id, team_id
> * BB9/[Bases on balls per 9 innings pitched](https://en.wikipedia.org/wiki/Bases_on_balls_per_9_innings_pitched): base on balls multiplied by 9, divided by innings
> * ERA/[Earned run average](https://en.wikipedia.org/wiki/Earned_run_average): total number of earned runs multiplied by 9, divided by innings pitched
> * PFR/[Power finesse ratio](https://en.wikipedia.org/wiki/Power_finesse_ratio): strikeouts plus walks divided by innings pitched
> * GF/[Ground ball fly ball ratio](https://en.wikipedia.org/wiki/Ground_ball_fly_ball_ratio): ground balls allowed divided by fly balls allowed
> * WHIP/[Walks and hits per inning pitched](https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched): average number of walks and hits allowed by the pitcher per inning
> * K9/[Strikeouts per 9 innings pitched](https://en.wikipedia.org/wiki/Strikeouts_per_9_innings_pitched): strikeouts times nine divided by innings pitched
> * BA/[Batting average](https://en.wikipedia.org/wiki/Batting_average_(baseball)): hits divided by at bats
> * SLG/[Slugging percentage](https://en.wikipedia.org/wiki/Slugging_percentage): total bases achieved on hits divided by at-bats
> * ISO/[Isolated power](https://en.wikipedia.org/wiki/Isolated_power): batting average minus slugging percentage
> * OBP/[On-base percentage](https://en.wikipedia.org/wiki/On-base_percentage): times reached base divided by at bats plus walks plus hit by pitch plus sacrifice flies
> * GDP/[Ground into double play](https://en.wikipedia.org/wiki/Double_play): number of ground ball hits that became double plays
* **final_results:** this combines both teams stats and game information
> * game_id
> * game_winner (winner_home_or_away)
> * binary_winner: this converts winner_home_or_away into 1 or 0 for modeling
> * All given stats from away_stats_rolling and home_stats_rolling
***

# **Feature Analysis**
My features, with the exception of game_winner were all continuous. For the sake of modeling, I added 'binary_winner' which converts 'H' and 'A' to 1 and 0 in order to avoid any mishaps within the data modeling process. 
## Correlation Matrix
I utilized a correlation matrix to examine the independent variables within the predictors and see if they are related. 
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/corr_matrix.png?raw=true)
***
## Violin Plots and Histograms
To further analyze the relationship I created a histogram and violin plot for each predictor and the response variable.
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/hometeamobphist.png)
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/hometeamobviolin.png)

## Brute Force 
I utilized Brute Force to gauge the correlation between independent predictors in order to determine
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/meanofresp.png)
This presented several issues for me because I was unable to minimize the amount of NAs in the data, so there are several gaps. 


## Mean of Response 

Next, I utilized Binned Mean of Response tables with the mean squared difference of each predictor with the response variable. 

![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/newplot%20(1).png)
I was finally able to figure this one out, initially all of my bins were coming up as the same size. I realized it was an issue with the actual plot, I was passing the incorrect value.

*** 

# **Models**
* ## Logistic Regression
I ran a logistic regression model on each feature, paired up with 'binary_winner' to analyze the correlation coefficient, p-values, and t-values. My model had a lot of discrepancies and was not showing any linear relationships. The confusion matrix showed that this model had .71 accuracy. 
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/logreg.png)
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/logregcm.png)
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/logregtable.png)

* ## k-Nearest Neighbor:
This model finds the similarities between test data and training data then tests that data within categories most similar. This was the second best performing model with a .66 accuracy score.
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/knncm.png)

* ## Random Forest Feature Importance 
Feature Importance assigns a score to predictors or features based on their accuracy in regard to the response variable. 
![](https://github.com/najahizquierdo/BDA602-Najah/blob/final/plots/feature_imp.png)
* Here we can see the home team's bb9 and era score fairly high in regard to the response variable. 




# Docker 
Docker compose was definitely a learning process. I was finally able to connect my python file after alot of trial and error. I was having issues connecting the socket but I finally was able to find a work around. I added the container name as the database name and then installed Jinja2 and that seemed to clear everything up. To run this program just hit docker compose build and docker compose up :)



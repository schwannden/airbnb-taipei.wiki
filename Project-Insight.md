# baseline.ipynb
1. during investigation, a larger `n_estimators` generally gives better performance
2. a critical insight is, cv test score and 202103 holdout score are not very comparable.
3. in a normal project, this issue should be first hand investigated, but this demo project intend to show more feature engineering, so baseline model stopped investigation for now. 
### Best RMSE achieved: RMSE: 3965.2254

# betterFE.ipynb
1. I performed some naive text processing based on work frequency, and this feature turned out to be not very useful. This is expected and blind text processing without insight usually does not contribute to good performance. However now since the framework is setup, one can further optimize.
2. I used neighboring pricing average as a feature for forecast, and based on model's feature importance, this is a very good feature. So it is promising to further investigate variation of this feature type, check out this [issue](https://github.com/schwannden/airbnb-taipei/issues/3)
### Best RMSE achieved: RMSE: 4220.8731

# multi_model.ipynb
1. after check on scores for various segment, we realized certain segment exhibit anomalies so large that it is messing up the final score, see this [issue](https://github.com/schwannden/airbnb-taipei/issues/2)
2. performance shows that segment performance variation is very large, it is worth optimize models for various segment first. Checkout this [issue](https://github.com/schwannden/airbnb-taipei/issues/4)
### Best RMSE achieved: RMSE: 4220.87314149.936
### Best RMSE achieved: RMSE (without 2 anomalies): 3465.0202
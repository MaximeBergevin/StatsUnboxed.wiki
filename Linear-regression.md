>**⚠️ This page assumes a working knowledge of R. An excellent <u>free</u> and <u>mostly official</u> resource is the book R for Data Science by Hadley Whickam. ⚠️** 

**Linear regression** is a foundational statistical technique used to model and analyze the relationship between one or more predictor variables and a response variable. At its core, **simple linear regression** involves **<u>finding a straight line </u>** **that best describes the linear relationship between a single predictor and the response**. This line, characterized by an equation of the form **$\hat{Y} = (\beta_0 + \beta_1X_i)$**, enables predictions and insights into how changes in the predictor affect the response. **Multiple linear regression** extends this concept to encompass several predictors, formulating an equation that includes multiple terms, each representing the influence of a different predictor. Despite the term "linear", it's important to understand that linear regression can model curved relationships as well; linearity refers to the coefficients in the equation, not necessarily to the shape of the graph. In other words, while the graph may appear curved, the equation remains linear regarding the predictors. This versatility makes linear regression a powerful tool across various fields, offering a simple yet effective way to unravel complex relationships within data and make informed predictions.


# Simple linear regression 
Simple linear regression is a powerful statistical method that allows us to explore the relationship between two quantitative variables. As its essence, it involves fitting a straight line to a set of data points in such a way that the line best represents the trend in the data. This line is described by the equation **$\hat{Y} = (\beta_0 + \beta_1X_i)$**, where $\hat{Y}$ represents the dependent variable (the hat says we are estimating y, our outcome), $X_i$ the independent variable for the observation $i$, $\beta_0$ the intercept, and $\beta_1$ the slope, or gradient, of the line.

Our objective is to apply and ✨**understand**✨ simple linear regression to a simulated dataset using R -- a versatile tool for statistical computing and graphics. Imagine we collected data on two key variables from 15 participants. The first variable is the VO<sub>2</sub>peak, which measures the maximum rate of oxygen consumption during incremental exercise and is a robust indicator of an individual's cardiovascular fitness. The second is the level of pain experienced when a thermal probe set at 45°C is applied to the forearm, which serves as a subjective measure of pain sensitivity. We aim to ascertain if there's a discernible trend indicating that an individual's cardiovascular fitness level, as measured by VO<sub>2</sub>peak, is associated with their perceived pain level in response to the thermal probe. If a significant relationship is found, it could provide insights into how physiological factors like fitness influence the perception of pain, potentially informing approaches in physical therapy and rehabilitation. 

Using R's robust suite of functions, we will plot our data, fit a regression line, and analyze the results to understand the nature of the relationship between VO<sub>2</sub>peak and pain levels. We'll examine the slope of the line to determine if there is a <u>positive</u> or <u>negative</u> correlation. This analysis will not only reveal any trends in our data but also demonstrate the utility of simple linear regression in investigating correlations between variables in the realm of health and exercise science.

## Let's simulate the data 🎲
R includes a suite of powerful random number generation (RNG) tools to generate data. In our case, we need to generate 1) **VO<sub>2</sub>peak** and 2) **pain level** data. To reflect what we would expect in real life, we need to ensure we have a negative relationship between both variables. In other words, we want to simulate data showing that pain level decreases as VO<sub>2</sub>peak increases. Here is how we can proceed.

```r
set.seed(42)
n <- 15 # Number of participants
# A tibble is a type of able used in R. They are similar to data frames.
simpleRegression.data <- tibble(
  # Set subject's unique ID from 1 to 15.
  id = 1:n,
  # Generate a set of 15 random numbers following a normal distribution with a
  # mean of 35 and a standard deviation of 10 (arbitrary values).
  vo2peak = rnorm(n, mean = 35, sd = 10),
  # Generate a set of 15 random numbers following a normal distribution that will
  # be negatively related to vo2peak
  pain = 7 - scale(vo2peak)[,1] + rnorm(n, mean = 0, sd = 1)
)
```
<details>
<summary>Code explanation </summary>

* `set.seed(42)`: This line controls the random number generator pattern. <u>Always</u> running this line before generating data ensures our example is reproducible. The value 42 was arbitrarily chosen and could have been any other number.

* `vo2peak = rnorm(n, mean = 35, sd = 10)`: This line generates a set of 15 random numbers following a normal distribution (`rnorm` means _random normal_). Our distribution will have a mean of 35 and a standard deviation of 10. These values were arbitrarily chosen, but reflect plausible data.

* `pain = 7 - scale(vo2peak)[,1] + rnorm(n, mean = 0, sd = 1)`: This line generates a set of 15 random numbers following a normal distribution. To ensure we have a negative relationship between both variables, we subtracted the Z-score of each VO<sub>2</sub>peak value from 7 (because why not 7 😊). To avoid a perfect relationship between both variable, we introduced random noise by adding some random value to our pain value using `rnorm(n, mean = 0, sd = 1)`.
</details>

## And now, let's find that optimal line 📉

The method to find the ✨best✨ line is quite simple: we simply want the line that is closest to all the observations. We achieve that by minimizing what we call the **residuals**. The residuals represent the _error_ of our model (i.e., the <u>regression line</u>). In other words, we are trying to minimize the red lines in <u>**Fig 1**</u>. Except, there is an issue... The residuals are calculated using $\epsilon_i = \hat{y}_i - y_i$, where $\epsilon_i$ represent the residual for observation $i$, $\hat{y}$ our predicted value (i.e., the line) and $y_i$ our observed value. Because some observations will be above and others below the line, we will be adding up positive and negative numbers. They will end up cancelling each other out (and in fact, the sum of all residuals is usually zero!). A neat way to eliminate this issue is by squaring the residuals before adding them up. Since a square can only be positive (e.g., $-2\times-2=4$), they will not cancel each other out. What we are trying to minimize is thus the sum of squared residuals, also called sum of squares error (SS<sub>e</sub>).

$$ SS_{e} = \sum_{i=1}^{n} (\hat{y}_i - y_i)^2 $$

This formula simply means that we are calculating the residuals for each observation and squaring them before adding them up. The SS<sub>e</sub> represents the error of our model. In other words, it is a measure of the _noise_, or random unsystematic variation, that is not captured by our model. We could also say that the SS<sub>e</sub> reflects how _badly_ our model, i.e., the line, predicts our data. While we usually want a precise model, we should remember that there will always be a degree of variability in our model. Having no errors would be highly suspicious. Above all, it would also indicate a problem of overfitting, where our model is fine-tuned to our data to a point where it becomes nearly useless in the real world.

<details><summary> 🎨 <u><b>Fig 1<b/></u>  Vizualisation of the residuals.</summary>

* **Blue triangles** represent the observation (i.e., what we measured).
* **Red lines** represent the residuals (i.e., the difference between the predicted values on the line and the observations).
* As expected, we also notice that the higher someone's VO<sub>2</sub>peak is, the lower his experienced pain will be.

![Figure 1. Residuals](https://github.com/MaximeBergevin/StatsUnboxed/blob/a95f405fefbb374b01d8446360d35e24dc16e0d5/General%20Linear%20Model/Figures/plot_regression-residuals.png)
</details>

### Optimisation method 🤖

Now that we have defined what residuals
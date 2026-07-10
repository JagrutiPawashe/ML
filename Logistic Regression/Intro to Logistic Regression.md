## Logistic Regression

When data scientists come across a new classification problem, the first algorithm that may come to mind is Logistic Regression. It is a supervised learning classification algorithm that is used to predict observations into a discrete set of classes. Practically, it is used to classify observations into different categories. Hence, its output is discrete in nature. Logistic Regression is also called Logit Regression. It is one of the simplest, most straightforward, and versatile classification algorithms, which is used to solve classification problems.   


In statistics, the Logistic Regression model is a widely used statistical model that is primarily used for classification purposes. It means that given a set of observations, the Logistic Regression algorithm helps us to classify these observations into two or more discrete classes. So, the target variable is discrete in nature.

**The Logistic Regression algorithm works as follows:**

**1. Implement a linear equation**  
Logistic Regression algorithm works by implementing a linear equation with independent or explanatory variables to predict a response value. For example, we consider the example of the number of hours studied and the probability of passing the exam. Here, the number of hours studied is the explanatory variable, and it is denoted by x1. The probability of passing the exam is the response or target variable, and it is denoted by y.

If we have one explanatory variable (x1) and one response variable (y), then the linear equation would be given mathematically with the following equation-  

y = β0 + β1x1  

Here, the coefficients β0 and β1 are the parameters of the model.

If there are multiple explanatory variables, then the above equation can be extended to

y = β0 + β1x1+ β2x2+……..+ βnxn

Here, the coefficients β0, β1, β2, and βn are the parameters of the model.

So, the predicted response value is given by the above equation and is denoted by y.


**2. Sigmoid Function**  
This predicted response value, denoted by y, is then converted into a probability value that lies between 0 and 1. We use the sigmoid function in order to map predicted values to probability values. This sigmoid function then maps any real value into a probability value between 0 and 1.

In machine learning, the sigmoid function is used to map predictions to probabilities. The sigmoid function has an S-shaped curve. It is also called the sigmoid curve.

A Sigmoid function is a special case of the Logistic function. It is given by the following mathematical formula.

Graphically, we can represent the sigmoid function with the following graph.

<img width="856" height="554" alt="image" src="https://github.com/user-attachments/assets/33b0c346-e9e1-4825-a66b-40367cf57691" />


**3. Decision boundary**  
The sigmoid function returns a probability value between 0 and 1. This probability value is then mapped to a discrete class, which is either “0” or “1”. In order to map this probability value to a discrete class (pass/fail, yes/no, true/false), we select a threshold value. This threshold value is called the decision boundary. Above this threshold value, we will map the probability values into class 1, and below it we will map values into class 0.  

Generally, the decision boundary is set to 0.5. So, if the probability value is 0.8 (> 0.5), we will map this observation to class 1. Similarly, if the probability value is 0.2 (< 0.5), we will map this observation to class 0. This is represented in the graph below-

<img width="830" height="468" alt="image" src="https://github.com/user-attachments/assets/25ce6e51-de83-4070-a11b-7bb1566096f1" />


**4. Making predictions**  
Now, we know about the sigmoid function and the decision boundary in logistic regression. We can use our knowledge of the sigmoid function and decision boundary to write a prediction function. A prediction function in logistic regression returns the probability of the observation being positive, Yes, or True. We call this class 1, and it is denoted by P(class = 1). If the probability inches closer to one, then we will be more confident about our model that the observation is in class 1; otherwise, it is in class 0.

#### Assumptions of Logistic Regression:

1. Linearity of the Log-Odds: Logistic Regression assumes a linear relationship between the log-odds of the dependent variable and the independent variables. Deviations from linearity can impact the model’s accuracy.
2. Independence of Observations: Each observation should be independent of others. In scenarios such as time-series data, where observations may be correlated, violating this assumption can undermine the model’s reliability.
3. Absence of Multicollinearity: The assumption of no multicollinearity suggests that predictor variables should not be highly correlated. High multicollinearity can make it challenging to assess the individual impact of each variable.
4. No Outliers: Outliers can disproportionately influence the model, affecting coefficients and potentially leading to erroneous conclusions. Robust techniques or data transformations may be necessary to mitigate their impact.
5. Binary or Ordinal Dependent Variable: Logistic Regression is designed for binary or ordinal outcomes. Attempting to apply it to non-binary problems can yield inaccurate results.
   
**Limitations of Logistic Regression:**

1. Linear Decision Boundary: The linear decision boundary may limit Logistic Regression in capturing complex relationships in the data. Non-linear relationships may require more sophisticated models.
2. Sensitive to Outliers: While outliers impact many models, Logistic Regression can be particularly sensitive. Extreme values can skew the coefficients and disproportionately influence predictions.
3. Impact of Irrelevant Variables: Including irrelevant variables can lead to overfitting and decrease model interpretability. Feature selection becomes crucial to maintain model efficiency.
4. Assumption of Independence: While independence is assumed, achieving it in real-world data can be challenging. Time series or spatial data may violate this assumption.





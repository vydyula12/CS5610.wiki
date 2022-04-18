### Coding Strategy

The data is in several different sheets (excel tabs) for each year. We needed to dynamically read the date based on the information available in "Summary" table. This decision was made to answer "What if we decided to consider another dataset?". Rather than having them mentioned in the R code, the Summary table helps the R to instruct what tables to pull from excel spreadsheets. 


![Code](https://github.com/vydyula12/CS5610/blob/aa87826e0699e087be226496489916c28fddcfca/plots/Code.png?raw=true)


This way we can add or remove additional tables into consideration.

### Observation

Below observations were provided as an example. We discuss more categories and plots in .rmd file and in the shiny app created for this project. 

#### Consumer Expenditure by Age Groups

![](https://github.com/vydyula12/CS5610/blob/main/plots/byage-Entertainment.png?raw=true)

Spending on Entertainment for most of the app groups changed in 2020. Except for the age group 35-44 years, we can observe all other groups have reduced their spending in this category.


#### Consumer Expenditure by occupation

![](https://github.com/vydyula12/CS5610/blob/main/plots/occupation-Food.png?raw=true)




#### Consumer Expenditure by education level
![](https://github.com/vydyula12/CS5610/blob/main/plots/byeducation-Entertainment.png?raw=true)




#### Correlation Consumer Expenditure and income 

![](https://github.com/vydyula12/CS5610/blob/main/plots/CorrelationWithIncome.png?raw=true)

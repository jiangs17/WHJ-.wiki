# P2 - Technical Report

## < Give information to protect people from cancer >
**Project: No Cancer Live Longer (NCdoubleL)** \
**Team member: Ziqing Wang, Sin Myung Han, Victoria Jiang**

Info-201: Technical Foundations of Informatics \
The Information School\
University of Washington\
Autumn 2019

## 1.0 Introduction

**1.1) Problem Situation** - The general problem situation is that more people are getting cancers at the same age compare to those people in the past. Direct stakeholders are the people with the cancer and indirect stakeholders are those people without cancers. The key fact in this problem is that although there have been countless developments in medical fields, the number of people suffering from the cancers are growing. Unfortunately, there are no policies that can stop people from having cancers because restricting people’s lifestyles such as eating behaviors are not ethnically right in these days. According to our research, there are many different efforts to fix this problem, but none of that information are attracting people until they see the symptoms of the cancer. Therefore, we decided to give really basic but core information to people in order to prevent them from getting cancer on the first hand. Reason we are so motivated in this project is because we do not want to see people losing their beloved family or friends from the cancer.

**1.2) What is the problem?** - The problem is that regardless of the age group, more people suffer from the cancers. There are humongous gaps in the efficiency of the medical fields between 1990s and these days. This means that medical field has been improved a lot over the time. However, more people are suffering from the cancer on these days.

**1.3) What does it matter?** - It has been proved that life expectancy in these days have been extended compare to that of the past. However, live longer is not always better when one has to live longer life with damaged and painful body condition. Unfortunately, more people are having cancers recently, and the way to overcome the cancer is through tons of painful medications that destroys one’s body. Therefore, everyone including those without cancers still need to be aware of such a horrible disease.

**1.4) How it will be addressed?** - We will address the problems using data sets, we will use functions from dplyr to reorganize the data into our desired format. Our project targets all the people within United States, and finally, bar chart, ggplot map, and pie chart will be used for the users to visualize our information.

## 2.0 Research questions
1. Does the number of people diagnosed with cancer differ by age groups?
2. What is the overview of the cancer case in the United States?
3. What are the common cancers in each state?

## 3.0 The data set(s)

* **Data set 1:** The first data set is from [Health Data](http://ghdx.healthdata.org/gbd-results-tool), and is named "number-of-people-with-cancer-by-age.csv". The data is published by **Institute for Health Metrics and Evaluation (IHME)**. The data was created because the institute's main goal is to discover the world's health data.I accessed it on [Cancer In World](https://ourworldindata.org/cancer). An observation is represented by values in entity, code, year,"Under-5s(people)", and so forth. In other words, an observation is a row in the dataset. For each observation, it has seven variables. The data set has 6468 observations. The data set represents the number of people with cancer. Given the country, people who had cancer from 1990 to 2017 are included while people who had cancer after 2017 or before 1990 are not included. By using the envisioning cards, I discovered the strength of the data set is that it shows the number of people with cancer in a diverse geographic way. The data set also considers children that are under five years old, which might sometimes be ignored by people because they would think cancers should not happen to the young. However, the weakness of the data set is that it lack of specific information for each country, for instance, it does not have number of people with cancer in each state in the United States. For the data wrangling part, I filtered the data into a data set that only includes the United States and saved it as "CancerByAge.csv". The data is reshaped into a data set with only 28 observations. There are no missing values in the data set. The details of the data set is included in the "Data Dictionary"

* **Datasets 2:** It was created by **American Cancer Society**, it was created in order to analyze cancer mortality rates by state-level. I accessed this dataset from [Cancer statistics](https://onlinelibrary.wiley.com/doi/full/10.3322/caac.21551). Observation represents all the states that are in **USA**, and each observations have twelve variables which shows the type of cancers. The dataset contains total of 52 observations and 11 variables which means that there are 51 States with 11 different types of cancers. This is not the subset of the larger datasets. Lastly, this datasets actually do represents the people, and only those people with cancers are included, and the rest of the people without cancers are excluded from this dataset.
Lastly, the strength of this dataset is that the stakeholders for our dataset are the people with the cancers, which means that they might be really curious and wanting to know about these facts because they can get information that could possibly help them to get cured or find the way to cure themselves. On the other hand, the weaknesses indirect-stakeholders may not give too much attentions to our datasets unless they have relatives or friends around them are stakeholders. I tried to find the exact dataset that i wanted, so i didn't have to really remove anything or add anymore data into it.

## 4.0 Information Visualizations

* **Info Visualization 1:** I used bar plot for visualizing the data set 1. When the user chooses different age groups, the bar plots will show the number of people with cancer vs years for the chosen age group. I used this information visualization to show that different age groups have different number of cancers in 1990 to 2017. This information visualization answer the first research question by showing that there is a difference between age groups and number of cancer. For each specific age group, it also show trends for the number of people with cancer.

* **Info Visualization 2：** In my visualization map, i decided to use USA map. Because i wanted to show the overview of the data with the visualized map, i had to make the USA map with the states on it. Then, i added the colors and the name of the state into my map, so when users first look at my map and they can easily recognize or observe what is going on with the data. Additionally, i add the side-panel that users can choose to see the specific type of cancer rate in USA.

* **Info Visualization 3:** This part will provide information about the last info visualization, which is making a pie chart.


## 5.0 Technical description of Shiny application
* Our shiny website is built by the ui and server.
* All the datasets are csv files and were read into r by the function `read.csv`, after loading into the data, we used `gather` function  to create new columns. The major libraries we used are `ggplot2`, `shiny`, `plotly`, `dplyr` and `tidyr`.  
* We created a data folder inside the main directory and stored all the csv files inside, and similarly, there’s a source folder that stores all the sources we made.
* Through statistical analysis, we are hoping to give people some simple insights about cancer and the current situation about it.

## 6.0 Conclusion
* We believe that the users will gain more conscience about cancer by looking at our statistical insights. However, we are only able to provide the broad information about the States or the country in general. It will be more useful if we can provide more detailed information.
* We were surprised by the dataset that so many more people are suffering from cancers, and it is still increasing, by collaborating on the project, ourselves gained more knowledge about cancer as well. At the meantime, we learned how to better work and communicate each other. We loved working with datasets, in the future all of us would like to pursue similar careers.

## References
[1] Ambient and household air pollution and health. (2019, July 12). Retrieved November 2, 2019, from https://www.who.int/airpollution/data/en/.

[2] Cancer Data and Statistics. (2019, July 9). Retrieved November 2, 2019, from https://www.cdc.gov/cancer/dcpc/data/index.htm.

[3] Cancer of Any Site - Cancer Stat Facts. (n.d.). Retrieved November 2, 2019, from https://seer.cancer.gov/statfacts/html/all.html.

[4] Comprehensive Cancer Information. (n.d.). Retrieved November 20, 2019, from https://www.cancer.gov/.

[5] Number of people with cancer. (n.d.). Retrieved November 2, 2019, from https://ourworldindata.org/grapher/number-of-people-with-cancer?time=1990..2017.

[6] Risk Factors for Cancer. (n.d.). Retrieved November 2, 2019, from https://www.cancer.gov/about-cancer/causes-prevention/risk.

[7] Roser, M., & Ritchie, H. (2015, July 3). Cancer. Retrieved November 2, 2019, from https://ourworldindata.org/cancer.

[8] SEER Cancer Statistics Review, 1975-2010 - Previous Version - SEER Cancer Statistics Review. (n.d.). Retrieved November 2, 2019, from https://seer.cancer.gov/archive/csr/1975_2010/index.html.

[9] Siegel, R. L., Miller, K. D., & Jemal, A. (2019, January 8). Cancer statistics, 2019. Retrieved November 20, 2019, from https://onlinelibrary.wiley.com/doi/full/10.3322/caac.21551.

[10] USCS Data Visualizations - CDC. (n.d.). Retrieved November 2, 2019, from https://gis.cdc.gov/Cancer/USCS/DataViz.html.

## Appendix 1: Data Dictionary
In this appendix, it will describe the variables that make up our data sets, including: The name of the variable, a description of its meaning, the data type, and the measurement type. A table containing those elements is following:

| Variable Name  | Description | Data Type     | Measurement Type   |
| :---           |    :----:   |   :----:      |     :---         |
| Entity         | full name of a country       | chr  | Nominal        |
| Code      | code for a country    | chr  | Nominal   |
| Under-5s (people) | The number of people who are under 5 years old have cancers.    | int  | Interval  |
| 50-69 year olds (people) | The number of people who are 50 to 69 years old have cancers.   | num | Interval  |
| 15-49 year olds (people) | The number of people who are 15 to 49 years old have cancers.   | num | Interval  |
| 5-14 year olds (people) | The number of people who are 5 to 14 years old have cancers.   | num | Interval  |
| 70+ year olds (people) | The number of people who are more than 70 years old have cancers.   | num | Interval  |
| Under5| The number of people who are under 5 years old have cancers.    | int  | Interval  |
| 50-69 | The number of people who are 50 to 69 years old have cancers.   | num | Interval  |
| 15-49  | The number of people who are 15 to 49 years old have cancers.   | num | Interval  |
| 5-14  | The number of people who are 5 to 14 years old have cancers.   | num | Interval  |
| 70 | The number of people who are more than 70 years old have cancers.   | num | Interval  |
| Year      | The year of the observation  | int  | Interval   |
| X      | The row of the observation  | int  | Interval   |
| state      | The name of the state  | chr  | Nominal   |
| ALL CASES      | The number of all cases of cancers in the state | chr  | Nominal   |
| FEMALE BREAST      | The number of cases of female breast cancers in the state | chr  | Nominal   |
| UTERINE CERVIX      | The number of cases of uterine cervix cancers in the state | chr  | Nominal   |
| COLON & RECTUM      | The number of cases of colon & rectum cancers in the state | chr  | Nominal   |
| UTERINE CORPUS      | The number of cases of uterine corpus cancers in the state | chr  | Nominal   |
| LEUKEMIA      | The number of cases of leukemia cancers in the state | chr  | Nominal   |
| LUNG & BRONCHUS      | The number of cases of lung & bronchus cancers in the state  | chr  | Nominal   |
| MELANOMA OF THE SKIN      | The number of cases of melanoma of the skin cancers in the state  | chr  | Nominal   |
| NON_HODGKIN LYMPHOMA      | The number of cases of non hodgkin lymphoma cancers in the state  | chr  | Nominal   |
| PROSTATE      | The number of cases of prostate cancers in the state  | chr  | Nominal   |
| URINARY BLADDER      | The number of cases of urinary bladder cancers in the state  | chr  | Nominal   |

## Appendix 2: Reflections
Reflections for each team member are following:
1. **Ziqing Wang:** From this project, I learned how to search for data, how to wrangle it, and how to visualize those complexed data into plots or graphs. I found it satisfying because I can present complicated data sets in an accessible form as a website. By having different sections, users would quickly learn information about cancer in the United States. However, when I was making the shiny application, I found it very frustrating because I have not used it before and afraid to fail in this project. In the future, I would be less stressful when I am using something new and be open to try new things. The project helps me develop a better coder in R language and Shiny applications. Even though the coding parts are hard for me, office hours are beneficial for me. Moreover, I also developed myself to think in a broader perspective. I am now not only focusing on the questions and solutions on direct stakeholders but also indirect stakeholders. Also, I developed myself as a better innovator by using the existing data sets to explore new issues.
2. **Victoria Jiang:** Our goal is to bring insights about cancer to the viewer so that people can be more aware of them. I was shocked with the research results about the amount of people with cancer, but at the same time, I also gained knowledge about cancer statistics. Personally, I think the processing of doing this project is both painful and satisfying. I was really upset when the code I wrote for hours didn’t run or got an error, the process of debugging is frustrating as well. But when the code finally worked and turned out exactly what I wanted I was really happy. The process of building shiny really forces me to think critically, I need to structure out the web with teammates and learn how to collaborate with others. Sometimes I have the visual of what I want the web to look like, but I’m unable to do it with my current ability, so I really hope to complete this in the future. At this point, I’m satisfied with what we have currently, although is tiring, I wish the final project can turn out better.
3. **Sin Myung Han**: Our main topic throughout the project was to find “How can we help the society or individuals?”. While I was working on my project, I learned not only those coding techniques, but also the ways to overcome the hardships. Since I have never learned how to use R, creating a visualization maps were insanely hard. Therefore, i spent tons of time on finding codes and still couldn’t find the correct codes that I needed. I was really frustrated because i felt like I am going to get in big troubles. However, there were many sources that could help me. Such as going to tutoring sections, or the office hours. In fact, I could successfully answer the questions that I needed to. In the future, as a coder, I will make sure to always work as a group and communicate more not only within the group, but also with other people as well. Lastly, this project gave me a strength to fight against the hardships instead of just giving up. I believe this experience will definitely derive me to become a better coder.

## Appendix 3: Use of Envisioning Cards
* We used the envisioning cards by firstly looking at the “key word” sides.     
* Then, we picked those that may be related to our project. After selecting those cards, we dived into the descriptions and questions or tasks given by the chosen cards.
* At last, we combined those ideas raised by the cards with our project.

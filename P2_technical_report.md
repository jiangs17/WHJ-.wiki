# P2 Technical Report

## < Give information to protect people from cancer >
**Project: No Cancer Live Longer (NCdoubleL)** \
**Team member: Ziqing Wang, Sin Myung Han, Victoria Jiang**

Info-201: Technical Foundations of Informatics \
The Information School\
University of Washington\
Autumn 2019

## 1.0 Introduction

# Need  to modify to fulfill P2 requirement

**1.1) Problem Situation** - Stakeholders are the people who get cancer, regardless of the type of cancer. The Annual incidence rate varies depending on the area and therefore, finding the factors that cause cancer is the key because there must be reasons for having a higher rate of incidence in certain areas. Such investigation is necessary with the consideration of the rapidly growing medical development has not been reached to the zero percent lethality from cancer. Therefore, it is important to give information that tells which type of factors cause a higher incidence rate in specific areas. There is no specific policy which regulates or force people to eat healthy or stop people from being exposed to the dangerous factors. However, in a moral sense, it is necessary to help people to have knowledge about those dangerous factors.

**1.2) What is the problem?** - Cancer is a widespread disease that can possibly occur in people everywhere. Also, its symptoms are hardly notable until cancer grows big enough. Once it reaches the terminal cancer stage, the person may not survive.  Also, the cancers are being caused by the different factors depends on the area. In fact, we decided to investigate all the factors that can possibly cause cancer such as daily dietary, environment in order to give information about how to avoid and prevent cancer in individuals area.

**1.3) What does it matter?** It matters because a big portion of people tend to be optimistic about their health until they feel significant changes or pain in their body. However, cancer is not a normal disease like a cold, it is very dangerous. Therefore, we want to give information to people about which factor is being a dangerous factor for them in the place where they live.

**1.4) How it will be addressed?** There are several ways we decided to use it in order to address the issue. We will examine the datasets that are collected through the internet along with the research questions. Create reflective paragraphs based on the results and eventually, we will turn the results into interactive maps that allows the users to visualize the output of our project.


## 2.0 Research questions
what are the research questions that you tackle? Research questions are specific, tractable, and interesting.
1. Does the number of people diagnosed with cancer differ by age groups?
2.
3.

## 3.0 The data set(s)
(1) Who created it?
(2) Why was it created?
(3) Where did you access it?
(4) What represents an “observation”?
(5) What “variables” does each observation have?
(6) How big is the data set? If it is a sub-set of a larger data set, how was the sub-set created?
(7) If the data set represents people, who has been included and who has been excluded?

You employ the envisioning cards to clarify the strengths and weaknesses of the data set(s).
You describe the strengths and the weaknesses of the data set.
Data wrangling. You discuss how you organized and cleaned your data. How did you reshape your data? How are missing values handled?
You refer to the appendix: Data Dictionary.


* Data set 1: The first data set is from [Health Data](http://ghdx.healthdata.org/gbd-results-tool), and is named "number-of-people-with-cancer-by-age.csv". The data is published by Institute for Health Metrics and Evaluation (IHME). The data was created because the institute's main goal is to discover the world's health data.I accessed it on [Cancer In World](https://ourworldindata.org/cancer). An observation is represented by values in entity, code, year,"Under-5s(people)", and so forth. In other words, an observation is a row in the dataset. For each observation, it has seven variables. The data set has 6468 observations. The data set represents the number of people with cancer. Given the country, people who had cancer from 1990 to 2017 are included while people who had cancer after 2017 or before 1990 are not included. By using the envisioning cards, I discovered the strength of the data set is that it shows the number of people with cancer in a diverse geographic way. The data set also considers children that are under five years old, which might sometimes be ignored by people because they would think cancers should not happen to the young. However, the weakness of the data set is that it lack of specific information for each country, for instance, it does not have number of people with cancer in each state in the United States. For the data wrangling part, I filtered the data into a data set that only includes the United States and saved it as "CancerByAge.csv". The data is reshaped into a data set with only 28 observations. There are no missing values in the data set. The details of the data set is included in the "Data Dictionary"


## 4.0 Information Visualizations
You describe your approach for visualizing the data sets. This section should be quite closely linked to your research questions.
You describe the specific choices you’ve made for visualizing the data

* Info Visualization 1: I used bar plot for visualizing the data set 1. When the user chooses different age groups, the bar plots will show the number of people with cancer vs years for the chosen age group. I used this information visualization to show that different age groups have different number of cancers in 1990 to 2017. This information visualization answer the first research question by showing that there is a difference between age groups and number of cancer. For each specific age group, it also show trends for the number of people with cancer.


## 5.0 Technical description of Shiny application
You describe how your Shiny application is built. You describe its major
components and how they work.
Key questions to answer:
(1) How did you load your data (e.g., .csv file, API, etc.)?
(2) What major libraries did you use?
(3) How did you organize your code (directories and code files)?
(4) What questions, if any, will you be answering with statistical analysis/machine learning?

* Info Visualization 1: I loaded the data via ".csv" file. After loading the data, I renamed the column names and used the gather function to created "Age_group" column. The major libraries I used are "shiny","ggplot2","dplyr",
"plotly",and "tidyr". I created a "data" folder to hold data files and a "source" folder to hold function that used to plot the graph. I also used source function to recall R files that contained the "plot" function. I can used the statistical analysis to answer my first research question.

## 6.0 Conclusion
(1) The strengths and weaknesses of the project;
(2) The main lessons that you learned; and
(3) The future work that you or someone else might pursue.


## Acknowledgements
Use this optional element to acknowledge anyone who substantially helped you with your project.

## References
[1] Ambient and household air pollution and health. (2019, July 12). Retrieved November 2, 2019, from https://www.who.int/airpollution/data/en/.

[2] Cancer Data and Statistics. (2019, July 9). Retrieved November 2, 2019, from https://www.cdc.gov/cancer/dcpc/data/index.htm.

[3] Cancer of Any Site - Cancer Stat Facts. (n.d.). Retrieved November 2, 2019, from https://seer.cancer.gov/statfacts/html/all.html.

[4] Comprehensive Cancer Information. (n.d.). Retrieved November 20, 2019, from https://www.cancer.gov/.

[5] Number of people with cancer. (n.d.). Retrieved November 2, 2019, from https://ourworldindata.org/grapher/number-of-people-with-cancer?time=1990..2017.

[6] Risk Factors for Cancer. (n.d.). Retrieved November 2, 2019, from https://www.cancer.gov/about-cancer/causes-prevention/risk.

[7] Roser, M., & Ritchie, H. (2015, July 3). Cancer. Retrieved November 2, 2019, from https://ourworldindata.org/cancer.

[8] SEER Cancer Statistics Review, 1975-2010 - Previous Version - SEER Cancer Statistics Review. (n.d.). Retrieved November 2, 2019, from https://seer.cancer.gov/archive/csr/1975_2010/index.html.

[8] USCS Data Visualizations - CDC. (n.d.). Retrieved November 2, 2019, from https://gis.cdc.gov/Cancer/USCS/DataViz.html.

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
In this appendix each team member should write a personal reflection on the project
[> 150 words]. Topics might include: What you learned, what you found
satisfying/frustrating, what you would do differently in the future, how the project
positioned you develop your identity for coder, thinker, and innovator, and so
forth.

## Appendix 3: Use of Envisioning Cards
In this appendix include a brief discussion of how you used the envisioning cards.

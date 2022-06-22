# WEEKLY REPORT

## **FIRST WEEK: Monday 6th June to Friday 10th June.**

Where from we started:
* Hypothesis to validate: relationship between GDP growth and social and economical indicators.
* Python language.
* "Our World in Data" as database.

Objective of the code:
Being able to take the data from the database files, perform statistical computations on them and get useful numerical and visual results to make conclusions. 

Development:
As we were not experts through Python, we started learning the fundamentals and basic functions throughout some videos: one recorded internally by Capgemini and the other ones mainly from Pluralsight courses, such as Python for Data Analysts, Pandas Fundamentals and Finding Relationships in Data.
 At the same time, we began programming the initial functions to open the files and have an overview of the data. Through this inspection of data, we observed that:
* Data was not normalized. 
* Depending on the indicator, its corresponding file was ordered in a different way.

Having in mind that these two observations implied a "problem" for us, we realized that the files (CSVs) available in the webpage Our World in Data were being extracted from other sources, mainly FAO. So, we decided to extract directly the data from there, getting the benefits of having data normalized and unified. We had 68 files that could be related to GDP growth. In each one, the information contained different categories such as country, year, units, value and others (these last ones considered not relevant for our study). Therefore, what we made was joining all the files, organizing data basing on the conditions of same country and year. So, what we got was a table containing the value of each indicator in each year and region. It is important to note that indicators´files were not all same size, some registering more ancient historical values or more in depth data by region than others.

## **SECOND WEEK: Monday 13th June to Friday 17th June.**
From last week work, we drew from the data joining. Now what we are working on is the definition of the data structure, what is extremely important as it is going to be the basis of our statistical study. The original data from the database had a structure that we have been changing and reorganizing because we identified it did not follow uniformity, in terms of categories naming, number and content.  

Despite the fact that we had clear our data structure, the amount of data to be integrated provoked that we changed our strategy. During these days we have implemented in our process spark methodology. After watching the tutorials, what we have done is to charge the data trough Spark languages. To continue, we have developed a loop that allows us to know which indicators don't follow the standard structure. This structure is formed by the columns: 'Element', 'Item', 'Area', 'Year', 'Unit' and 'Value'. On the other hand, indicators which don't contain these ones should be modified manually.

Then, what has been done consists of reading the data of each indicator from the main directory and creating the structure defined previously. All the data is structured around the 'Area' and the 'Year' to integrate all the values in a similar way.

Finally, all the standard indicators should be joined in a csv file and this one will be transformed into a parquet format. Moreover, we will do the corresponding partitions to apply parallel work of Spark. During this week we have only done small tests to test the code, so, we will explain this process in detail in the next report.

Another issue we faced has been the oversaturation of data. We have so many indicators in so many countries with historical records all together. So, we have decided that for a more accurate study, we should focus better. With that aim, we made a selection of the countries we were going to study and grouping them by geographical location and economic similarity.
The groups conformed are:
EEUU+China (2)
Europe (10): Germany, France, Sweden, UK, Spain, Croatia, Poland, Greece, Austria, Netherlands.
Persian Gulf (7): Iraq, Qatar, UAE, Saudi Arabia, Azerbaijan, Yemen, Oman.
North Africa (6): Algeria, Egypt, Libya, Israel, Turkey, Morocco.
Africa (8): Senegal, South Africa, Liberia, Mozambique, Cameroon, Nigeria, Ghana.
East Asia (7): Bangladesh, India, Vietnam, Thailand, Indonesia, Philippines, South Korea.
LATAM (10): Mexico, Brazil, Argentina, Perú, Venezuela, Colombia, Chile, Panama, Costa Rica.
In this way, there is a total of 50 countries to be studied according to the different indicators which will be defined on next steps.

The last challenge we have faced is that the data downloaded of FAOSTAT didn't contain information about all interesting variables. At the beginning of the project we defined a set of indicators to develop the initial hypotheses. These ones were: 
Literacy, Financing education, Migration, Mobility (Global and local as well as People and commerce), International trading, Fertility rate, Healthcare, Employment in agriculture, Renewable energy, Mortality, Outside investment, Land use, Contamination, Alcoholism, Tech adoption, Loneliness and social connections, Working hours, Trust, Optimism and pessimism, Gender inequality, Violence and peacekeeping and Global education. 
To posse data of all the variables we have decided to work with a new database from The World Bank page. 

## **THIRD WEEK: Monday 20th June to Friday 24th June.**
Once we have selected the final Database from The World Bank page, we have filtered the indicators and its variables to be measured. The final structure through which we are going to work is this one:
![image](https://user-images.githubusercontent.com/107245623/174995509-da1ca312-aaf0-4735-af6f-a23b9ed555bc.png)

Then, with this information stored, we have normalized all the csv's, including the principle one, the GDP of the 50 countries selected. 
The process of Normalization consist of studying if the data follow a normal distribution or if they have outliers which should be omitted or studied in a specific way. So, the five steps which has been followed are:

1-Rename the indicators as an easy way. For example, the indicator -¡Total alcohol consumption per capita (liters of pure alcohol, projected estimates, 15+ years of age) has been renamed as Alcoholism.

2-Divide the whole Database into groups according to the Country Code.

3-Substitute the null values by the mean of each indicator to each country.

4-Detect outliers and remove it. Moreover, we have showed them with graphs to better visualization.

5-Study the normal distribution of each indicator.

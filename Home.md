Welcome to the LongNHANES wiki!

Authors: Gabriel Odom, Tendai Gwanzura, Kazi Tanvir Hasan

Date created: 2/2/2023

The National Health and Nutrition Examination Survey (NHANES) is a program of studies designed to assess the health and nutritional status of adults and children in the United States. The survey combines interviews and physical examinations to produce a dataset containing Demographic, Dietary, Questionnaire and Laboratory Data. The survey collects cross sectional data over a period of time. However there have been challenges in combining the datasets to look at the data for long periods of time.

This project aims to create combined data from 1999 to 2018.

For this proof of concept we will utilize specific tables based on the research interests at the Florida International University, Robert Stempel College of Public Health which include:  

* Demographic variables (including income)
* Blood Heavy Metals 
* Cardiovascular Outcomes (including blood pressure)
* Blood Cholesterol
* Smoking Status
* Alcohol Use
* Drug Use

We are creating a .csv file (`FILE NAME HERE`) with the general name, the year, and the specific name of the table in that year.


The process includes the following steps:

1.	Open r longNHANES project.
2.	Create new script in file code (Some script based on 'NHANES' R package) to download data. 
3.	Upload raw data and metadata into one drive and git hub.
4.	Wrangle meta first to get a description of data 
5.	Load in library tidy verse
6.	Load in meta data
7.	Import data 


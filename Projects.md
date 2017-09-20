1. Employee Exit Prediction

2. Salary Prediction
* Median weekly earnings of full-time wage and salary workers by detailed occupation and sex.
* Occupation: Job title as given from BLS. Industry summaries are given in ALL CAPS.
* All_workers: Number of workers male and female, in thousands.
* All_weekly: Median weekly income including male and female workers, in USD.
* M_workers: Number of male workers, in thousands.
* M_weekly: Median weekly income for male workers, in USD.
* F_workers: Number of female workers, in thousands.
* F_weekly: Median weekly income for female workers, in USD

https://github.com/zekelabs/data-science-ml-foundation-10/blob/master/incomes-by-career-and-gender.zip

Questions
* Show sectors doing good/bad on gender equality

Hints:
* df = df[~(df.M_weekly == 'Na')]
* df = df[~(df.F_weekly == 'Na')]

3. Fake news detection


***


1. Predicting which application in a cluster will go down based on traps generated
2. Click & Revenue prediction using marketing data
3. Predicting which parts of devices like UPS/lift so as to improve customer experience
4. Finding right category of review comments.
5. Summarizing comments for a product
6. Finding  better match of CV for a JD
7. Predicting Bus cancellations for providing travelers contingency plan
8. Predicting possible customer from clicks

## Predicting which application in a cluster will go down based on traps generated
ABC is a data storage company. These data storage servers have many application running on them continuously which the clients use to monitor/analyze their data. These applications generate various traps for different scenarios. Based on these traps predicting when the server will go down.

## Click & Revenue prediction using marketing data
XYZ is a marketing division which plans various marketing events. It has records of many such previous events. Finding out the best marketing plan for higher clicks or revenue. Different marketing plans involve - google adwords, facebook, events etc.

## Predicting category for review comments  
UVW is bus aggregator. Passengers comments on each bus agency, travel etc. And, this is in huge numbers. For best customer service, such reviews needs critical evaluation by expert teams. Predicting right category based on content so that right team address them.

## Finding  better match of CV for a JD
XYZ is an agency where different companies provides Job Description for their requirements.This company gathers CV of lakhs of candidates across the country. Predicting the right CV for a particular JD of a specific company to improve conversion rate. This reduced number of interviews required to select a candidate.

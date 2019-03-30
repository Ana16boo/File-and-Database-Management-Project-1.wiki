## General Overview
The program created uses simple command-line interface that allows a user to select and execute 6 different functions (Question 1 to 6) or exit an application. He/she can choose to:
1. Show all reviewers for a paper
2. Show all potential reviewers for a paper
3. Show all reviewers that have specific number of reviews
4. Show how in how many sessions authors participate in
5. Create a pie chart of the top 5 most popular areas
6. For each reviewer, give a bar chart of their average review scores for each category

A diagram showing the flow of data within the application is presented below.
![](https://cdn.discordapp.com/attachments/541078751287443456/561355736207327232/diagram.jpg)

## Detailed Design
* **main():** The first prompt is to enter the database location. Then, presents 6 functions to the user and prompts the user to choose one of them or exit the program.  Input from 1-6 corresponds to each question. 7 is inputted to quit the program.

* **question1():** This function shows the emails of all reviewers that have reviewed the chosen paper. At first, program shows first page of all papers and gives the option of selecting one of them or going to another page. “N” or “P” inputs are used to navigate between pages and if one of them is chosen, papers are outputted from that particular page. Once a paper is chosen (by inputting paper Id) program prints emails of all reviewers that have reviewed the paper. 

* **question2():** The user is shown 5 papers and given the option of selecting a paper or viewing more papers by pressing “N’ or viewing previous papers by pressing “P”. After the user selects a valid paper, all potential reviewers are shown. Potential reviewers are reviewers who have the same area of expertise as the paper and if a reviewer has already reviewed a paper then they cannot review it again. If a paper has no potential reviewers then ‘[]’ is outputted.

* **question3():** This function shows all the reviewers, who have reviewed a select range of papers. The function prompts the user to enter a lower and upper bound for the range. Then for the select range, the emails of the reviewers are displayed.
 
* **question4():** This function shows in how many sessions author/s participate in. At first function asks the user if user wants to see a summary including all authors or output for an individual author. If summary is chosen, a bar plot of all individual authors and how many sessions they participate in is shown. If individual output is chosen, program at first outputs all authors’ emails that have accepted papers. Then it prompts a user to choose one (by inputting author’s email). If author exists in the database, program outputs author’s email and a number that represents in how many sessions he/she is going to present.
 
* **question5():** In this function a pie chart of the 5 most popular areas are shown. However, if there are less than 5 areas, then a pie chart of those areas is shown. Additionally, if there are more than 5 areas and there are ties between those areas, then more than 5 areas will be taken into account. 

* **question6():** In this function the average scores of each category are shown in the form of a stacked bar chart. 



Our testing strategy involved utilizing python’s exception handlers (try and except) to handle various cases such as invalid user input and value errors. This bug was prevalent when it came to selecting a valid question from the user terminal as well as questions 1-3 where valid papers and number ranges were required to carry out the nature of the question. 

Another testing strategy that was used was to create sample test cases in the instance of question 5, where we had to take ties into account. For instance, if there were 6 areas, but there was a 2 way tie amongst them then all 6 areas had to be outputted. Other test cases that we went through:

**main():**
* Input all function numbers (1 - 6) and check that they go to the specific function without fail by printing any statements in the question function.
* Input other numbers (not 1-6) and see if program still doesn’t crash but says that input is not a valid choice and prompts the user to try again

**question1():**
* test if “n” input goes to the next page
* test if “p” input goes to the previous page
* try to input “p” if you are currently on the first page
* try to input “n” if you are currently on the last page
* test other incorrect input (ex. “book”)
* try empty input
* try to input an existing paper (ex. 3)

**question2():**
* test if “n” input goes to the next page
* test if “p” input goes to the previous page
* try to input “p” if you are currently on the first page
* try to input “n” if you are currently on the last page
* test other incorrect input
* try empty input

**question3():**	
* Test whether the lower bound input is an integer.
* Test whether the upper bound is an integer
* Try empty input 

**question4():** 
Choosing individual or summary:
  * test incorrect input (not 1 or 2) (ex. “5” or “e”)
    * try inputting 1
    * try inputting 2
Check summary option:
  * check if a correct bar plot is outputted
Check individual option:
  * input correct author’s email (ex. 'Harry@Email')
  * try invalid input (ex. ‘Harry’)

**question5(): **
* changed the database to test for the event that there were less than 5 most popular areas
* changed the database to test for the event that there were more than 5 areas that were equally as popular (in the event of the tie) 

**question6(): **
* Manipulated the database to double check the results of the graph
* Manipulated the number of reviewers
* Manipulated the scores given by reviewers
 

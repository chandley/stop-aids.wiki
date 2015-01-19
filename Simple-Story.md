Administrator

* In order to get students to engage with politicians
* As an administrator 
* I want to be able to put questions on the system

Scenario: Create a new question
* Given there are no questions on the system
* When I enter a question
* Then I see the question on the system

Scenario: Create list of allowed answers
* Given I choose a question
* When I set a list of allowed answers
* Then I see the allowed answers for the question

## Student - slightly engaged

* In order to be able to join in political discussions
* As I am a student moderately engaged in politics
* I want to find my local candidates

Scenario: Get constituency from postcode
* Given I am not logged in?
* When put my postcode into the website
* Then I see my constituency name

## Student - highly engaged

* In order to blog about local issues
* As I am a student engaged in politics
* I want to ask candidates questions

Scenario: show a list of local candidates
* Given I have given my postcode
* When I ask the system to show my local candidates
* Then I see a list of candidates

Scenario: choose a candidate from a list
* Given I see a list of local candidates
* When I choose a candidate
* Then I am invited to ask the candidate a question

Scenario: Choose existing question
* Given I see questions on the system
* When I choose to ask the question to a candidate
* Then I see a confirmation I have asked the question

Scenario: See list of unanswered questions
* Given I have asked a question which is not yet answered
* When I ask to see a list of my questions
* Then I should see my question 

Scenario: See response to question
* Given I have asked a question which is answered
* When I ask to see a list of my questions
* Then I should see my question with the response from candidate

Scenario: Get notified of new response
* Given I have asked a question which is not yet answered
* When the candidate answers my question
* Then I should get a message from the system

Scenario: Get notified on Twitter
* Given that my question has been answered
* When I check my twitter
* I should see the answer

Scenario: Start a dialog
* Given I can see the answer on my twitter feed
* When I respond
* I should be able to have a dialog with the PPC

## Candidate

* In order to get more votes
* As a political candidate
* I want to make students care about voting for me


Scenario: Answer specific question - choose answer
* Given I have been asked a question 
* And a list of allowed answers is set
* When I choose an answer
* Then I get a confirmation 

Scenario: Answer specific question - free answer
* Given I have been asked a question 
* And a list of allowed answers is not set
* When I type in an answer
* Then I get a confirmation 

Scenario: See most popular questions first
* Given I have been asked several questions from multiple students
* When I view the questions
* Then I see the most popular questions at the top of list

Scenario: See list of questions 
* Given I have been asked several questions 
* When I view all the questions
* Then I should see a list of questions

Scenario: See list of unanswered questions 
* Given I have been asked several questions, and have replied to some
* When I view the unanswered questions
* Then I should see a list of unanswered questions only

Scenario: See list of answered questions 
* Given I have been asked several questions, and have replied to some
* When I view the answered questions
* Then I should see a list of answered questions only, with the answers



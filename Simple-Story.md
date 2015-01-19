Administrator

* As an administrator who wants political engagement
* To get students to ask questions
* I want to be able to put questions on the system

Scenario: Create a new question
* I log into the system and see no questions
* I enter a question
* I see the question on the system

Student - slightly engaged


* As I am a student interested a bit in politics
* I want to find my local candidates
* So that I can talk about them in the bar

Scenario: Get constituency from postcode
* Given I am not logged in?
* When put my postcode into the website
* Then I see my constituency name

* As I am a student interested in a local issue
* I want to ask questions of candidates
* So that I can write a blogpost

Scenario: choose a candidate from a list
* Given I see a list of local candidates
* When I choose a candidate
* Then I am invited to ask the candidate a question

Scenario: show a list of local candidates
* Given I have given my postcode
* When I ask the system to show my local candidates
* Then I see a list of candidates

Scenario: Choose existing question
* Given I am a logged in user
* When I see a question on the system
* And I choose to ask the question to a candidate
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
* When the candidate replies to my question
* Then I should get a message from the system





I
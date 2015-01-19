Administrator

As an administrator who wants political engagement
To get students to ask questions
I want to be able to put questions on the system

Scenario: Create a new question
I log into the system and see no questions
I enter a question
I see the question on the system

Student - slightly engaged


As I am a student interested a bit
I want to find my local candidates
So that I can talk about them in the bar

Scenario: Get constituency from postcode
Given I am not logged in?
When put my postcode into the website
Then I see my constituency name

Scenario: Choose existing question
Given I am logged in
When I see a question on the system
And I choose to ask the question to a candidate
Then I see a confirmation I have asked the question








I
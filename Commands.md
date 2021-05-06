List of commands and their functionality.

How the commands are supposed to work

Feature: (prefix)courses

_(Prefix)courses_'s purpose is to give the user an overview of the users current courses/available courses.

Scenario Outline: See available courses
Given I have written command _(prefix)courses_
When I enter
Then the result should be the bot responding with a message containing all current courses/available courses for the user

Feature: (prefix)subscribe

_(Prefix)subscribe_'s purpose is give the user an option to be notified every time a teacher (someone?) makes an announcement on Canvas.

Scenario Outline: Getting notified when a teacher makes an announcement on Canvas
Given I have subscribed to a course
When an announcement gets made on Canvas
Then the result should be the bot posting a message with the announcement in the given Discord chat 
.unsubcribe
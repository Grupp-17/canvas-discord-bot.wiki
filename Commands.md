List of commands and their functionality.

How the commands are supposed to work

## Features

**Feature: (prefix)courses**

_(Prefix)courses_'s purpose is to give the user an overview of the users current courses/available courses.

Scenario Outline: See available courses  
Given I have written command _(prefix)courses_.    
When I enter   
Then the result should be the bot responding with a message containing all current courses/available courses for the user




**Feature: (prefix)subscribe**

_(Prefix)subscribe_'s purpose is to give the user an option to be notified every time someone makes an announcement on Canvas.

Scenario Outline: Getting notified when someone makes an announcement on Canvas   
Given I have subscribed to a course   
When an announcement gets made on Canvas    
Then the result should be the bot posting a message with the announcement in the given Discord text chat 




**Feature: (prefix)unsubcribe**

_(Prefix)unsubscribe_'s purpose is to give the user an option to undo a subscription to a course. 

Scenario Outline: Getting rid of notifications from a course    
Given I have unsubscribed from a course   
When an announcement gets made on Canvas   
Then the result should be that the bot does not post a message with the announcement in the previous given Discord text chat    

## Planned features

**Planned feature: (Prefix)today**

_(Prefix)today's_ purpose is to show what courses the user has for the current day, including what time and whit what teacher.

Scenario Outline: Wanting to know today's schedule
Given I have written the command _(prefix)today_   
When I enter   
Then the result should be that the bot delivers a message listing todays courses, including what time and with what teacher



**Planned feature: (Prefix)assignments**

_(Prefix)assignments purpose is to give the user an overview of all current assignments.

Scenario outline: Wanting to know current assignments
Given I have written the command _(prefix)assignments_   
When I enter   
Then the result should be that the bot delivers a message listing current assignments, including the related course and the deadline for each assignment
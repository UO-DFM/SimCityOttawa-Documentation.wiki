## Description

A calendar functionality is required to track events for the player. Specifically, work related events need to be able to be stored in this calendar to figure out conflicts that may arise with workplace scheduling. The calendar functionality also allows for generation of Tasks by creating conflicts and storing of Tasks as events.

### Design
* There will be a calendar class to hold all events
* There will be individual classes for scheduling of work into the calendar
* There will be a class for handling of conflicts


### Requirements
* The calendar must not contain any conflicts
* Score will be calculated passively on an in-game weekly basis based on the events stored in the calendar for that week
# Description

Tasks are randomized events with certain characteristics that have an impact to the player score. They require the users input to make a decision which affect the player score based on player values.

## Design
* Tasks include a scenario description and a set of decision choices
* Tasks are all associated with one or more categories
* Tasks are created by the physician team

## Types
* Tasks can be generic (friends birthday/wedding)
* Tasks can be specific to work (taking over a co-workers shift)
* Tasks can be academic if enabled (teaching about medicine)
* Tasks can be related to partner or kids if player chose to have partner or kids


## Requirements
* Tasks must replace existing events in the calendar
* Tasks must have values that affect player score
  * Tasks must have a value for personal happiness score (can be 0 or negative)
  * Tasks must have a value for community score (can be 0 or negative)
  * Tasks must have a value for family score (can be 0 or negative)
  * Tasks must have a value for wealth score (can be 0 or negative)
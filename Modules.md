Modules
=======

These are the modules that are responsible for managing user data.

## Data_Manager
- load
- save
- verify
- clear

## Start

**User**
- name
- surname
- mbti
- life_keys\[2\] (string)

## Mission
### Roles
- roles\[6\] - Array containing the checked roles
- Add(role_name) - Add a role to the array. When the role is checked.
- Remove(role_name) - Remove a role from the array. When the role is unchecked.

### Skills
- skills\[6\] - Array containing the checked skills
- Add(skill_name) - Add a skill to the array. When the skill is checked.
- Remove(skill_name) - Remove a skill from the array. When the skill is unchecked.

### Passions
Strings:
- movie_scene
- one_thing
- change
- alive
- give_up
- summary

### Dreams
Strings:
- past
- dreams_child
- dreams_current
- summary

### People_ID
Strings:
- hero
- influences
- identify
- character
- summary

### Spoken_Words
Strings:
- words
- summary

## Career
### People
- people\[x\] - String array containing checked item names
- Add
- Remove

### Priorities
- priorities\[x\] - String array containing checked item names
- Add
- Remove

### Work_Environment
Strings:
- ideal
- creative
- structure
- undefined
- summary

## Analysis
This module will get information from other modules and display it in GUI.

Colour Values:
- roles
- skills
- life keys
- themes

Strings:
- theme_1
- theme_2
- theme_3
- theme_4

### Mission
Display Summaries:
- Passions
- People
- Words
- Dreams

### Career
Display Summaries:
- Priorities
- People
- Work
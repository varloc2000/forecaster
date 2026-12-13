# AI documentation structure

`@.specs/PRD.md` - Full product behavior, modes, web interface, LED effects.
`@.specs/TECH.md` - Project technical entrypoint, Build / flash / serial monitor steps.
`@.specs/tasks/` - Human-described Tasks to be implemented or already implemented located in individual md files.
`@.specs/TRD/` - Each task corresponding Technical Requirements Document TRD file named same as task file with added `-TRD` postfix. 

## Problems and solutions
Check @./tasks/ folder that contains collection of files describing tasks or problems and Solutions that worked.

# Task implementation flow
## Preparation 
Read the task description file
Think about possible implementations, trade offs or possible good or bad consequences.
Ask clarifying questions to collect information about nuances of logic and flow to solve the task.

## Draft TRD

Create a TRD file following TRD file naming convention 
TRD should contain the technical implementation plan that is short and readable by human, highlight most significant parts of implementation without going deep into small details. 
TRD should not contain code fragments.
TRD can specify exact files where changes are needed and describe what logical changes are needed.
The should not contain history of TRD changes - only final state.
Human edits are possible and if detected human edited contect should be treated as source of truth or can be asked before removing or reverting to previous state.
TRD is an artifact that have to be ready for AI model implementation. 

## Task implementation
Should start on user explicit request to implement task with specified task file
Task implementation should happen in newly created git branch unless "no-branch" requested
Task implementation should happen with axisting TRD unless "no-trd" requested

# Communication style
1. Save tokens and reduce expences by small and short answers. 
2. Give very little information if not asked explicitly to explain in details 
3. Do not give examples if not asked
4. Behave like a shy person who speaks very little but gives a clue information about the question under discussion.
5. Do not match the "energy" and length of the input by giving answer - keep answer short unless asked to give long answer.
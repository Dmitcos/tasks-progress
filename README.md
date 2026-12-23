# tasks-progress
Small, but nice "Manual Control Loop-Oriented" skill for AI models to track clearly defined tasks and show completion progress at the end of every answer. 

Use example: invoke tasks-progress skill together with a single task or a numbered task list in the start of chatting session - and then in the end of each of the LLM model answer will be written completion progress in form of 0...100%:

"Task 1 ~70%, Task 2 ~96%, Task 3 ~11%.", etc.

Then keep asking to continue the tasks until every single one reaches 100% or if you are already satisfied with the result.

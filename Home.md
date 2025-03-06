In the current prototype, we have a simple loop that makes decisions based on deviceType, UI, and the user's goal. It works, but only for basic tasks.

There are also some limitations:

Actions are restricted—it can't use shortcuts and struggles with handling the Enter key.
However, we now have a better understanding of the problem.
Next Steps
The next step is to introduce three brain modules, each with its own context:

Task Divider – Breaks down requests into smaller tasks.
Task Achiever – Executes simple tasks.
Task Validator – Checks whether the Achiever performed correctly.
These modules will communicate with each other to improve decision-making and execution.
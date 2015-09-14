# Welcome to the Scheduler wiki!

## Background
For one of my projects i need to perform a repetitive task, at first time i have used cronie, but the smallest interval for cronie is one minute. I digged into search engine but didn't find anything usefull and most important i didn't find anything reliable. So, i have decided to write myself a scheduler to achieve small time interval than cronie and that is sufficient reliable for my project.

## Features
Scheduler's key features are:

* milliseconds intervals
* process overlap check

### Milliseconds intervals
Scheduler is built around java Timer object, so you can choose repetitive interval down to 1 millisecond, if your machine can do this.

### Process overlap check
You can ask Scheduler to not start a new process if previous is still running, so you don't need to write guard code in your software to avoid this; Scheduler take care of this.
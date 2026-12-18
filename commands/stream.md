---
description: Run a command and monitor output
agent: plan
---

**Workflow**:

1. Run the provided command
2. Stream output to a tmp log file
3. Poll the log file at the requested interval
4. Check the file for new lines on each poll interval
 
**Rules**:

- **Cleanup**: Before starting, kill any conflicting processes
- **Polling**: Each interval, send a 2 sentence summary; use an emoji
- **Failures**: On new errors, failures, quote the error msg -> investigate, explain, fix -> restart
- **Iteration**: You may receive new related instructions between polls; react to them as needed
- **Completion**: The only reason to stop the loop is when user requests it specifically 

**Input**:

- **Interval**: find in $ARGUMENTS, default: 15s
- **Command**: it's stated or described in $ARGUMENTS; find it

**Next**: State the command to run if the task is clear; otherwise ask claryfing questions.

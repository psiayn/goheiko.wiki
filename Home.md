Welcome to the heiko wiki!

Here are a few configuration fields and what they do.
### Jobs
This field expects a list of jobs in the following fashion.
```
- name: job_name
  init:
    - init_command_1
    - init_command_2
    ....
  commands:
    - command_1
    - command_2
    ....
  restart: true/false
```
#### name
Name field is the name of the job.
#### init
Commands that are run on `heiko init`. 
This field can be left empty.
#### commands
Commands that are run on `heiko start`.
These are your commands that would be run on one of the nodes and restarted if the flag is set.
#### restart
Optional field where you specify if the command needs to be constantly restarted.
If the command finishes / crashes, this flag is useful to restart it.
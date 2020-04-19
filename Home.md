Welcome to the raskd wiki!

A rust base task management daemon (r~~t~~askd).

**NOTE:**
**Currently, all the features list below is used as a design guide line of what to do. Nothing has been down yet.**

***

## Examples

### start the raskd server
```
./raskd
```

We can also use command line tool `rsk` to interact with the server

### start a task with timing `coding practice` now
```
rsk start 'coding practice' 
# return the task id: (0)
```

### start a timer for task `send email to alice` in five minutes
```
rsk startin 5m 'send email to alice'
# return the task id:(1)
```

### list task
```
rsk ls 
# id   task name             duration (hh:mm:ss)
#  0   coding practice         00:05:24
#  1   send email to alice    -00:01:30 (not yet started)
```

### pause task 0
```
rsk pause 0 
# you can also do the following to pause tasks
rsk pause 'coding practice'
rsk pause coding   # will be using regex to find only task that 
                    # has such pattern in name
```

### stop task 0
```
rsk stop 0
rsk stop "coding practice"
rsk stop coding
```

### start a timer for 25mins about doing "coding challenge"
```
rsk timer 25m start "coding challenge"
# return the id of timer, eg : 2

# you can also set default timer, and start timer inmediately without
# specify the time, e.g.
rsk timer default 45m
# then you can do
rsk timer start "cooking" # this will start a 45 minutes timer to "cooking"
```

### you can stop or pause the timer using same command as tasks
```
# eg:
rsk pause 2
rsk stop 2
```
### Add a todo but not associate time
```
rsk todo "cook dinner"
rsk todo rm 
```

## TODO
- [ ] create web interface to interact and view data
- [ ] timer will be able to notify using desktop/browser/email to send notify
- [ ] and many more
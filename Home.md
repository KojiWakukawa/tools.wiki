# **Byobuを利用して複数ホストにSSHするbashスクリプト**


```bash
#!/bin/bash

if [ -n "$SESSION" ];then
  session=$SESSION
else
  session=multissh-`date +%s`
fi
window=multissh

### Create Byobu Session
byobu new-session -d -n $window -s $session

### ssh login
byobu send-keys "ssh $1" C-m
shift

for i in $*;do
byobu split-window
byobu select-layout tiled
byobu send-keys "ssh $i" C-m
done

byobu select-pane -t 0

### synchronize-panes on
byobu set-window-option synchronize-panes on
synchronize-panes onbyobu set-window-option synchronize-panes onbyobu set-window-option synchronize-panes on
### attach session
byobu attach-session -t $session
```

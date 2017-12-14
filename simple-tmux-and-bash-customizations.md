very bare bones customizations 

### tmux
```
# use C-a
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix
 
# better pane splitting
bind \ split-window -h
bind - split-window -v
unbind '"'
unbind %
```


### bashrc
```
# Set the colors for the prompt
BLUE="\[\e[0;36m\]"
DEFAULT="\[\e[0m\]"
GOLD="\[\e[0;33m\]"
# other gold: \[\e[33;1m\]
YELLOW="\[\e[1;93m\]"

# bolds username yellow, directory path in normal yellow
export PS1="$YELLOW\u$GOLD[\w]$BLUE\$(parse_git_branch) $DEFAULT\$ "
```

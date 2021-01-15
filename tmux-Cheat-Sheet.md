TMUX Cheat Sheet

Create a new session: tmux or tmux new -s name

Detach from session: tmux detach or ctrl-b + d

Show existing sessions: tmux ls

Attach to a session: tmux attach -t session# or name

Kill a session: tmux kill-session -t session# or name

Ctrl-b shortcuts:
S lists sessions
$ renames the current session
D detach from current session
C creates new window
, renames the current window
W lists windows
% splits horizontally
“ splits vertically
N changes to next window
P changes to previous window
H moves to the left pane
J moves to the pane below
L moves to the right pane
K moves to the top pane
Q shows pane numbers
O toggles between panes
{ and } swap to next and previous panes
! breaks the pane out of the window
X kills the current pane

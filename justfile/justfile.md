# Justfile

https://just.systems/man/en/introduction.html

https://github.com/casey/just


## Setup

```bash

brew install just

mkdir -p ~/.local/share/bash-completion/
just --completions bash > ~/.local/share/bash-completion/just.bash

cat << EOF >> ~/.bashrc

alias j=just
source ~/.local/share/bash-completion/just.bash 
complete -F _just j

EOF

```
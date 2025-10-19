
# Direnv

https://direnv.net/

The installation has two parts.

Install the package or binary, which is presented in this document
hook into your shell.

https://direnv.net/docs/hook.html

Setup

```bash

# Install
curl -sfL https://direnv.net/install.sh | bash

# Hook into bash

cat << EOF >> ~/.bashrc

eval "\$(direnv hook bash)"

EOF

source ~/.bashrc

echo export FOO=foo > .envrc

```
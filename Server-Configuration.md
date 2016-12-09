The AuthN server is configured through environment variables.

# `RSA_PUBLIC_KEY`

_REQUIRED_

The public key must be in PEM format. If you've run `ssh-keygen -N '' -f keratin-authn-rsa`, then you can get the PEM public key by copying the entire output of `ssh-keygen -e -m pem -f keratin-authn-rsa`.

Some systems (e.g. Heroku) make it easy to add multi-line environment variables. If your system does not, you may collapse the public key into a single line by replacing all line breaks with `\n` characters.

# `RSA_PRIVATE_KEY`


The AuthN server is configured through environment variables.

# `RSA_PUBLIC_KEY`

_REQUIRED_

The public key must be in PEM format. If you've run `ssh-keygen -N '' -f keratin-authn-rsa`, then you can get the PEM public key by copying the entire output of `ssh-keygen -e -m pem -f keratin-authn-rsa`.

Some systems (e.g. Heroku) make it easy to add multi-line environment variables. If your system does not, you may collapse the public key into a single line by replacing all line breaks with `\n` characters.

# `RSA_PRIVATE_KEY`

_REQUIRED_

The private key must be in PEM format, with no passphrase. If you've run `ssh-keygen -N '' -f keratin-authn-rsa`, then you can get the PEM private key by copying the entire output of `cat keratin-authn-rsa`.

Some systems (e.g. Heroku) make it easy to add multi-line environment variables. If your system does not, you may collapse the public key into a single line by replacing all line breaks with `\n` characters.

# `ACCESS_TOKEN_TTL`

_TYPE_: integer (seconds)
_DEFAULT_: `3600`

This setting controls how long the access tokens (aka application sessions) will live. This is an important precaution because it allows the AuthN server to revoke sessions (e.g. on logout) with confidence that any related access tokens will expire soon and have limited damage potential.

Worried about short sessions? Applications can and should implement a periodic refresh process to keep the effective session alive much longer than the expiry listed here. The [keratin/authn-js](https://github.com/keratin/authn-js) client library implements a half-life maintenance strategy when you configure it to manage sessions. This strategy will attempt to refresh the session when it has half-expired, or earlier if there's reason to severely distrust the client's clock. If a user closes their client and doesn't return before the access token expires, the refresh logic will restore their session on the first page load.
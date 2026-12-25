# hermes-oauth-app

Homepage and privacy policy for **Hermes Gmail Read Only**, the Google OAuth client of a personal, self-hosted
[Hermes Agent](https://hermes-agent.nousresearch.com/docs) assistant. Google requires these two public pages
before an OAuth app can leave "Testing" status.

- Homepage: https://hzliu036.github.io/hermes-oauth-app/
- Privacy policy: https://hzliu036.github.io/hermes-oauth-app/privacy.html
- OAuth redirect page: https://hzliu036.github.io/hermes-oauth-app/callback.html — shows the authorization code so it
  can be copied back from a phone. It loads nothing else and sends the code nowhere; the code is useless without the
  client secret and PKCE verifier that stay on the developer's computer.

The app is used only by its developer; there is nothing to install or sign up for here.

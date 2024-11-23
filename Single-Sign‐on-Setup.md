Setting up single sign-on is a fairly straight-forward process, in this example I'll be using Authentik, but it's definitely possible to use other providers if you know how to set them up. If you wish to contribute instructions for other providers, feel free.

## Authentik Side
We need to set ByteStash up as an application, I'll be using Authentik for this, but you can use any provider you like.
1. Create a new application in Authentik, I prefer to use the Wizard as it does everything for you but you can do it manually if you prefer

![image](https://github.com/user-attachments/assets/1e38b4bf-a0f1-49a6-90ce-414ac7ec2558)

2. Enter your application details and click "Next"

![image](https://github.com/user-attachments/assets/165c7b5e-a582-4db0-b963-a86bc0e6f771)

3. Select OAuth2/OIDC in Provider Type

![image](https://github.com/user-attachments/assets/6f6e7266-f795-439b-9524-a7c0bbe9c577)

4. Fill in the required Provider Type fields, keep a note of the `Client ID` and `Client Secret`, you will need it later

![image](https://github.com/user-attachments/assets/08a8302f-8af9-49b7-8fb6-c4da47032328)

5. In the "Redirect URIs/Origins" field, enter `https://bytestash.mydomain.com/api/auth/oidc/callback`, replacing `https://bytestash.mydomain.com` with your actual domain name, do not include a forward slash at the end, make sure the protocol matches what your browser shows (http/https). If you run into any trouble, a good way to check the link is the examine the link on the failure page, the link will include a redirect_url that should match (with char replacements) what you have in the "Redirect URIs/Origins" field

That should be it on the Authentik side!

## ByteStash Side
ByteStash will do most of the heavy lifting, you just have to provide it with some details as environment variables:
```
- OIDC_ENABLED=true
- OIDC_DISPLAY_NAME=
- OIDC_ISSUER_URL=
- OIDC_CLIENT_ID=
- OIDC_CLIENT_SECRET=
- OIDC_SCOPES=
```
Let's go through the settings:

- `OIDC_ENABLED`
  - `true` or `false`
  - Fairly obvious, whether to use SSO or not
- `OIDC_DISPLAY_NAME`
  - e.g. `Authentik`, `Authelia`
  - Optional, will replace the Login page text "Sign in with XYZ", defaults to "Single Sign-on"
- `OIDC_ISSUER_URL`
  - An SSL enabled link to your authenticator
  - Where are the SSO details coming from? e.g. https://authentik.mydomain.com/application/o/bytestash/ for authentik
- `OIDC_CLIENT_ID`
  - The Client ID as defined when setting up the application in Authentik (or other), see above
- `OIDC_CLIENT_SECRET`
  - The Client Secret as defined when setting up the application in Authentik (or other), see above
- `OIDC_SCOPES`
  - Defaults to `openid profile email`
  - Unless you really need to configure this, just leave it out (or blank)

That should be it, restart ByteStash and login with your SSO provider.

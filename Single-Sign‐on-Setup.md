Setting up single sign-on is a fairly straight-forward process, see below for tailored setup instructions, if your OIDC provider isn't listed, see if you can follow a closely matched alternative and update the instructions with your provider once you figure it out!

<details>
  <summary>Authentik</summary>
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
</details>

<details>
  <summary>Authelia</summary>

Assumptions:
 - Authelia is running on `https://authelia.DOMAIN.COM`
 - Bytestash is running on `https://bytestash.DOMAIN.COM`
 - You have Authelia configured and working with OIDC.
 - The client ID of Bytestash is `bytestash`

In the below change `DOMAIN.COM` to match your own domain.

Firstly generate your client secret with

```
docker run --rm authelia/authelia:latest \
    authelia crypto hash generate pbkdf2 \
    --variant sha512 \
    --random \
    --random.length 72 \
    --random.charset \
    rfc3986
```
Which should generate an output as follows:
```
Random Password: xS3Ptwi_oegChWfMw3IP8YBHBj4Jqrl__TYgX5YkDPpj85NCz5g-flexHTMuEOimBRtnfIff
Digest: $pbkdf2-sha512$310000$f7tw1h7FknGGc5BywsyI5A$wxQi7UpEpy/WOXLiTnu/9etVmWmWGDXgrvGilC0svbbMV/INpDQIeJj/of5r31X4ULl/xDxB5xLp3614jkfBmA
```

The `Random Password` should be used as the value for `OIDC_CLIENT_SECRET` in Bytestash which means our Bytestash environmental variables will be as follows:
```yaml
            - OIDC_ENABLED=true
            - OIDC_DISPLAY_NAME=Authelia
            - OIDC_ISSUER_URL=https://authelia.DOMAIN.COM
            - OIDC_CLIENT_ID=bytestash
            - OIDC_CLIENT_SECRET=xS3Ptwi_oegChWfMw3IP8YBHBj4Jqrl__TYgX5YkDPpj85NCz5g-flexHTMuEOimBRtnfIff
            - OIDC_SCOPES="openid profile email groups"
```

In the OIDC setup in Authelia the `Digest` is used for the `client_secret`

```yaml
      - client_id: bytestash
        client_name: Bytestash
        client_secret: $pbkdf2-sha512$310000$f7tw1h7FknGGc5BywsyI5A$wxQi7UpEpy/WOXLiTnu/9etVmWmWGDXgrvGilC0svbbMV/INpDQIeJj/of5r31X4ULl/xDxB5xLp3614jkfBmA
        public: false
        authorization_policy: two_factor
        consent_mode: explicit
        scopes:
          - openid
          - groups
          - email
          - profile
        redirect_uris:
          - https://bytestash.DOMAIN.COM/api/auth/oidc/callback
        token_endpoint_auth_method: 'client_secret_post'
```

Restart Authelia to pick up the new config and you should be able to use SSO with Bytestash
</details>

<details>
  <summary>Keycloak</summary>
We need to create/configure a new client in Keycloak for ByteStash

1. Create a new client by selecting clients on the sidebar, then "Create Client", from there give the client an ID (I'm using bytestash) and if you want a name and description, then click next.

![create client](https://github.com/user-attachments/assets/8cba803d-53f9-447c-93ea-7854b273d3da)

2. Here you need to enable "Client Authentication", everything else can stay default (if you want to control access to ByteStash based on custom policies you will need to enable Authorization)

![config client](https://github.com/user-attachments/assets/7b402d15-4344-455d-945a-bb7376baebff)

3. Now set up the Root, Home, and redirect URIs. Usually root and home are the same but adjust for your environment. Redirect URI needs to support `/api/auth/oidc/callback`, you can define it explicitly or use wildcards. Click Save.

![config client 2](https://github.com/user-attachments/assets/31794965-d993-499e-98e6-c6019ce6b73e)

4. Open your newly created client and go to the credentials tab, copy your Client Secret as you will need this for the ByteStash config

![create client4](https://github.com/user-attachments/assets/4f9904fe-04ee-421d-87b9-baca0b7f7765)

5. Finally, you will need the issuer URL for your keycloak realm, you can find it by going to realm settings and following the OpenID Endpoint Configuration link at the bottom of the page

![create client5](https://github.com/user-attachments/assets/6782a71e-bc37-4062-b2b6-77d7180ac1a2)

That should have you setup in Keycloak, just get the ByteStash side sorted and you will be good to go!
</details>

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
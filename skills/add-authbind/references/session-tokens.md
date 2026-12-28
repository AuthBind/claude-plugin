# Session tokens and roles

The browser library keeps the session token fresh; one token lives about a minute. The app asks for it right before each request to its server and sends it in the Authorization header. A phone app gets the same token.

## What it says

| Claim | Meaning |
| --- | --- |
| iss | The side's Frontend API address; check it |
| sub | The user's id |
| sid | The session's id |
| azp | The site that asked for the token; check it against the app's own sites. A phone app's token has none |
| org_id, org_slug, org_role, org_permissions | The active organization, when there is one |
| pla | The plan: the letter o or u for organization or user, a colon, and the plan's slug |
| fea | The features of that plan |

The app can add claims of its own in the settings of the side.

## Checking access

- In the browser, the library's has check takes a role, a permission, a plan or a feature. It is for showing and hiding.
- On the server, read the same claims from the checked token. This check protects the data.
- Check the signature with the JWKS address from get_instance. It follows a change of signing key by itself; a copied key does not.

## What to expect

- An ended token is refused. The library asks for a fresh one by itself.
- A token from a site that is not the app's own is refused.
- When the app needs an organization and the token has none, send the person to choose or make one. The organization switcher does that.

## Tokens for another service

Supabase and Convex read AuthBind's token directly. Make a template with create_session_token_template; get_setup_guide has the claims each of them needs.

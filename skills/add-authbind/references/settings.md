# Settings

get_instance shows the settings of one side and update_instance changes them. Send only what changes, in the same shape; the rest stays. A list is replaced as a whole.

## What people say, and what to change

| The user says | What to do |
| --- | --- |
| Only my customers may get in | mode in sign_up is restricted; add people with create_user or invite_to_organization |
| Only people from our company | allowlist in sign_up on, and the company's domain with add_access_rule |
| I want to approve everybody first | mode in sign_up is waitlist; list_waitlist and approve_waitlist_entry |
| No passwords, please | email_code in sign_in is on; people type a code from their email |
| Fingerprint or face | enabled in passkeys is on |
| I get fake accounts | enabled in bot_protection, and block_disposable_emails in sign_up |
| Companies should have several users | enabled, users_can_create and auto_create_first in organizations are on |
| It should look like my brand | logo_url and color in branding; a picture from the computer is uploaded in the dashboard |
| Say it in our own words | get_sign_in_texts, then update_sign_in_texts |
| Tell me when somebody signs up | notify_emails in sign_up, a list of addresses |
| Greet new people by email | enabled in welcome_email, inside sign_up |
| I want to sell a monthly plan | create_plan, then get_dashboard_page with payment_provider |
| I want to give a discount | create_coupon and create_promotion_code |
| How many people use it, and do they come back | get_daily_activity, get_return_rate and get_usage |
| How much do I earn | get_revenue |
| Let customers pay for what they use | create_meter, then get_dashboard_page with usage_price for its price |
| Sell something extra beside the plan | create_add_on |

## Sign-in and sign-up

| Setting | What it does |
| --- | --- |
| email_code in sign_in | Sign-in and sign-up with a code by email |
| mode in sign_up | public: anyone. restricted: only invited people and users the app creates. waitlist: people ask to be let in |
| require_name in sign_up | A new account gives a first and last name |
| block_disposable_emails in sign_up | Turns away throw-away email providers |
| rules in sign_up | The app's own rules by email domain, country, network or address: block, challenge or allow. The first one that fits decides |
| min_email_domain_age_days in sign_up | Turns away email domains registered fewer days ago |
| allowlist and blocklist in sign_up | Switch the lists of add_access_rule on |

- set_social_sign_in switches a provider such as Google or GitHub on or off. AuthBind's shared test app works on the development side only. For real people the user enters the app's own details in the AuthBind dashboard.
- list_waitlist shows who is waiting. approve_waitlist_entry emails the person.
- get_sign_in_texts and update_sign_in_texts change the words of the sign-in pages, language by language.

## Organizations

| Setting | What it does |
| --- | --- |
| enabled in organizations | People can belong to organizations |
| required in organizations | Everybody has an active organization; who has none makes one after signing in |
| auto_create_first in organizations | A new person without an invitation gets an organization of their own |
| users_can_create in organizations | People may make organizations themselves |

## Sessions

| Setting | What it does |
| --- | --- |
| lifetime_seconds in session | How long a sign-in lasts; 7 days when not set |
| app_lifetime_seconds in session | The same for the product's own phone apps |
| multi_session in session | Several accounts side by side in one browser |
| claims in session_token | Claims of the app's own in the session token |

## API keys for the app's users

users and organizations in api_keys let people make keys for the app's own API. list_user_api_keys shows them, never the key itself, and revoke_user_api_key ends one.

## Apps and AI assistants of the app's users

- save_oauth_scope names what other apps may ask people to allow; list_oauth_scopes and remove_oauth_scope look after the list.
- get_agent_activity and list_agent_feedback show how assistants use the app's own server, and what they reported.

## Emails and custom fields

- list_email_kinds shows every email the app's users can get; list_sent_emails and list_text_messages show what went out.
- fill_custom_field copies a value from metadata into a custom field. Count first, say the number, then fill.

## Webhooks

- create_webhook adds an https address and the event types it gets. There are events for users, organizations, members, invitations and subscriptions; list_webhooks names them all.
- The user reads the signing secret on the Webhooks page of the dashboard and keeps it on the server, which checks every delivery with it.
- test_webhook sends a test event, and list_webhook_deliveries shows how the address answered.

## Plans

- create_plan makes a plan the app offers its own users or organizations. Prices are in the smallest unit of the currency, so 1900 is 19 dollars. A plan for organizations can have a price for each member beyond the included ones.
- Making a plan charges nobody. The user connects the payment provider and changes prices in the AuthBind dashboard.
- list_subscriptions shows who is on which plan. list_payments, list_refunds, list_disputes and get_revenue show the money side; they change nothing.
- list_discounts shows who has a coupon. update_coupon and update_promotion_code switch one off.
- get_customer_usage, get_customer_wallet and list_customer_add_ons show one customer.

## Plan limits of the workspace

A feature that the workspace's AuthBind plan does not include is refused with a message that names it. Tell the user; don't work around it.

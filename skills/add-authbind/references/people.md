# People and organizations

Every tool here works on one side of an application. Take the side's id from get_application, and say which side you are looking at when the user has both.

## Users

- list_users finds people by a part of their name, email address or id. get_user has one person's details.
- create_user makes an account with an email address and sends no email. The person signs in with a code sent to that address.
- update_user changes a name, a username, the app's own id for the person, or the public metadata. Public metadata is replaced as a whole, so read it first and send it complete.
- ban_user stops somebody from signing in and ends their sessions; unban_user lets them in again.
- require_new_password makes somebody choose a new password and signs them out everywhere, for example after their mailbox was stolen.
- list_sessions shows where somebody is signed in, and revoke_session signs out one browser or phone.
- list_connected_apps shows which apps and assistants somebody let in, and disconnect_app ends that. list_passkeys names their passkeys.
- list_duplicate_accounts finds people who seem to have more than one account.

## Organizations

- Organizations are switched on in the settings of the side first.
- create_organization can name a user as its first admin.
- add_organization_member adds somebody who has an account. invite_to_organization emails somebody an invitation, so check the address with the user before you send it.
- change_member_role gives another role. An organization keeps at least one admin.
- remove_organization_member takes somebody out of the organization; their account stays.
- list_membership_requests shows who asked to join by their email domain; accept_membership_request lets them in.
- add_organization_domain lets colleagues with the same email domain join; list_organization_domains, update_organization_domain and remove_organization_domain look after it.

## Roles and permissions

- Two roles are always there: admin and member. list_roles shows them with the app's own roles.
- Make a permission for each thing the app protects with create_permission, then a role that has it with create_role.
- update_role replaces the whole list of permissions, so send the complete list.
- remove_role works only for a role nobody has.

## Trouble signing up

list_sign_up_refusals says why somebody was turned away in the last 30 days. When the reason is a rule of the app, tell the user which rule it is and let them decide.

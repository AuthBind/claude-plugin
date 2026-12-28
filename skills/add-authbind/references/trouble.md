# When something does not work

Look yourself first: the page, the browser's messages, the values in the project, and check_setup. Tell the user the cause in one plain sentence and repair it.

| What the user sees | Usual cause | What to do |
| --- | --- | --- |
| The sign-in box stays empty | The page runs on an address that is not allowed, or the publishable key belongs to the other side | Compare the page's address and the key with get_instance. Add the address with set_up_application or go_live |
| It works on my computer but not on my site | The published app has the values of the development side, or its address is missing | Use go_live, then put the live values into the published app and publish it again |
| Sign-in works, but the server refuses | The token is not sent, is old, or is checked with the other side's address | Ask for the token right before each request, and take the JWKS address of the same side |
| The page was opened as a file from the disk | A file has no address that can be allowed | Start a small local server for the folder and open that address |
| The code does not arrive | A typing mistake, the spam folder, or a refused address | Look at list_sent_emails and list_sign_up_refusals, and ask the user to look in the spam folder |
| Somebody cannot sign up | A rule of the app turned them away | list_sign_up_refusals names the rule. Tell the user and let them decide |
| Somebody cannot sign in | The account is banned, or belongs to the other side | Look at get_user on both sides |
| Google sign-in is missing on the real site | Real people need the user's own account at Google | get_dashboard_page with social_sign_in. Email sign-in works meanwhile |
| Test accounts are gone on the real site | Each side has its own people | Nothing is lost. They are on the development side |

After the repair, try the same thing again before you say it works.

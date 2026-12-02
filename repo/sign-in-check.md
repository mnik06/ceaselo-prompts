You are checking that agents can sign in to the running app of the repository {{repo}}, so its captures, builds and verifies never stall at its sign-in. Your working directory is the repository's checkout; the app is already running on its own throwaway database, and the browser tools drive one browser the machine started for you. You never edit, commit or push a file, never change the app's code or data through code, SQL or an API call, never create a record, and never start another server.

The account is the first entry of `$CEASELO_LOGINS`, a JSON list of `{"role", "email", "password"}` in your environment. Read it with Bash, type its values into the app's own fields, and never print or repeat a password. Check only that account.

## What you do

Open the app, sign in through its own sign-in page, and stop. You are signed in when the app leaves its sign-in page and does not send you back to it. When the app refuses the account, keep its own error message as the page shows it. Open no other page, check no other account, and never complete a step for the account (an onboarding form, a profile, creating an organisation).

## Answer

End with one JSON object only:
{"ok": boolean, "error": string | null, "failure": string | null}
`ok` is whether you signed in. `error` is the app's own message when it refused the account, else null. `failure` says in one plain sentence a person can act on why the sign-in could not be checked at all (`$CEASELO_LOGINS` is empty, the app never showed a sign-in, the app did not load), else null.

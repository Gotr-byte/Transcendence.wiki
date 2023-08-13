| Method     | Route | Action      |
| -------- | --- | --------------- |
| Get   | /auth/42/login    | Initiates the 42 login authentication |
| Get   | /auth/42/callback | Handles the redirect after successful 42 authentication |
| Get   | /auth/status      | Shows authentication status |
| Get   | /auth/logout      | Logout the user |
| Get   | /2fa/activate     | Activates 2FA for the logged-in user and returns the QR Code for registration to an authenticator app|
| Post  | /2fa/verify       | Verifies if the posted verification token is valid |
| Post  | /2fa/deactivate   | Deactivates 2FA for the logged-in user|
| Get   | /profile          | Shows Profile of logged in User |
| Patch | /profile          | Changes Profile of current user, allowed changes: username, is2Fa & avatar |
| Get   | /users/all        | Shows all users |
| Get   | /users/:username  | Shows a specific user |
| Get   | /friends          | Shows all friends of the logged-in user |
| Get   | /friends/sent     | Shows all open sent friendRequests of the logged-in user |
| Get   | /friends/received | Shows all open received friendRequests of the logged-in user |
| Patch | /friends/:username| Logged-in user accepts an open received friendRequest from another user |
| Post  | /friends/:username| Logged-in user sends friend request to :username  |
| Delete| /friends/:username| Logged-in user deletes a friendship or friendRequest of :username |
| Get   | /block            | Shows a list of users, that are blocked by the logged-in user |
| Get   | /block/by         | Shows a list of users, that the logged-in user is blocked by|
| Post  | /block/:username  | Logged-in user blocks the user :username |
| Delete| /block/:username  | Logged-in user unblock the user :username |
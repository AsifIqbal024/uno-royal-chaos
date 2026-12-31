# UNO Royal Chaos — Friends Edition

A royal-themed, browser-based UNO game for private games with friends.

## GitHub Pages

1. Upload the contents of this folder to the root of your GitHub repository.
2. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. Open the published Pages URL.

## Firebase setup

This build uses the Firebase project configured in `index.html` and Firebase Anonymous Authentication.

1. In Firebase Console, enable **Authentication → Sign-in method → Anonymous**.
2. Ensure Firestore is enabled.
3. Review `firestore.rules` before publishing them. These rules are for a trusted friends-only test and are not suitable for a public game. The game currently stores hands in the shared room document, so authenticated room members can potentially inspect or alter shared game state.
4. Do not use unrestricted rules such as `allow read, write: if true` on a public deployment.

## Included changes

- UNO must be declared while holding exactly two cards, before playing down to one. The game transaction rejects a human player's second-last-card play if UNO was not declared first.
- The Wild / Wild Draw Four colour selector has a more elaborate royal decree treatment.
- Homepage, avatar selection and game typography receive additional royal styling.
- Active player seats and the local player's panel have stronger turn highlighting.
- Card drag layers and motion have been adjusted to improve visibility and responsiveness.

## Important testing note

This is a client-side friends build. It has not been verified against your live Firebase project or tested in a four-browser multiplayer session. Test room creation, joining, UNO declaration/catching, Wild colour selection, reconnecting and leaving before relying on it for a game night. Public launch requires server-authoritative move validation and private player hands.

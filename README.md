# G Sync OAuth relay

This folder is a free static OAuth relay for the Obsidian G Sync mobile flow.
It is designed to be uploaded to a public GitHub Pages repository.

The relay does not store secrets, run a backend, or collect analytics. It only
receives Google's OAuth redirect and immediately opens Obsidian with:

```text
obsidian://g-sync/oauth?code=...&state=...
```

## Files

- `index.html`: public homepage for Google OAuth brand verification.
- `oauth.html`: OAuth redirect relay page. Register this exact URL in Google Cloud.
- `privacy.html`: privacy policy for the Google OAuth consent screen.
- `terms.html`: terms page for the Google OAuth consent screen.
- `.nojekyll`: tells GitHub Pages to serve the files directly.

## Free GitHub Pages setup

1. Create a public GitHub repository, for example:

   ```text
   g-sync-oauth-relay
   ```

2. Upload the contents of this `oauth-relay/` folder to the repository root.
   The repository root should contain `index.html`, `oauth.html`,
   `privacy.html`, `terms.html`, and `.nojekyll`.

3. In GitHub, open the repository and go to:

   ```text
   Settings -> Pages
   ```

4. Under **Build and deployment**, set:

   ```text
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
   ```

5. Wait until GitHub shows the published URL. For a project repository it is
   usually:

   ```text
   https://killuazoldyck184.github.io/g-sync-oauth-relay/
   ```

6. Your OAuth relay URL is:

   ```text
   https://killuazoldyck184.github.io/g-sync-oauth-relay/oauth.html
   ```

7. Test the relay on a phone with Obsidian installed:

   ```text
   https://killuazoldyck184.github.io/g-sync-oauth-relay/oauth.html?code=test-code&state=test-state
   ```

   It should try to open Obsidian. If the plugin is not waiting for a sign-in
   callback, Obsidian may open without completing anything. That is expected for
   this manual test.

## Google Cloud setup

1. Open Google Cloud Console.
2. Select the same project used by G Sync.
3. Enable **Google Drive API** if it is not already enabled.
4. Open **Google Auth Platform -> Branding** or **OAuth consent screen**.
5. Use these values:

   ```text
   App name: G Sync
   User support email: mahmoodxbahnsawy@gmail.com
   App home page: https://killuazoldyck184.github.io/g-sync-oauth-relay/
   App privacy policy: https://killuazoldyck184.github.io/g-sync-oauth-relay/privacy.html
   App terms of service: https://killuazoldyck184.github.io/g-sync-oauth-relay/terms.html
   Developer contact email: mahmoodxbahnsawy@gmail.com
   ```

6. Open **Data Access** or **Scopes** and declare only:

   ```text
   https://www.googleapis.com/auth/drive.file
   ```

7. Open **Clients** or **Credentials**.
8. Create an OAuth client:

   ```text
   Application type: Web application
   Name: G Sync mobile
   Authorized redirect URI:
     https://killuazoldyck184.github.io/g-sync-oauth-relay/oauth.html
   Authorized JavaScript origin, if Google asks:
     https://killuazoldyck184.github.io
   ```

9. Copy the Web client ID and Web client secret.
   This relay is static and does not exchange tokens. The plugin exchanges the
   code on-device, so the current free setup must send the Web client secret to
   Google's token endpoint from the plugin.

10. In the plugin repository, set these constants in `src/constants.ts`:

    ```ts
    export const GOOGLE_MOBILE_CLIENT_ID =
      "YOUR_WEB_CLIENT_ID.apps.googleusercontent.com";
    export const GOOGLE_MOBILE_CLIENT_SECRET = "YOUR_WEB_CLIENT_SECRET";
    export const GOOGLE_MOBILE_RELAY_REDIRECT_URI =
      "https://killuazoldyck184.github.io/g-sync-oauth-relay/oauth.html";
    ```

11. Rebuild the plugin:

    ```bash
    npm run build
    ```

12. Copy `main.js`, `manifest.json`, and `styles.css` to the Obsidian mobile
    plugin folder you use for testing.

## Verification notes

GitHub Pages is free and works well for testing. For formal Google OAuth brand
verification, Google may require the app homepage and privacy policy to be on a
domain you own and can verify in Google Search Console. If Google rejects a
`github.io` URL for brand verification, the relay can still work for testing,
but full verification usually requires a custom domain.

If the mobile token exchange fails with `invalid_client`, Google is requiring a
confidential Web client token exchange. A static relay cannot fix that because it
cannot safely store a client secret. The free no-relay/no-backend alternative is
Google's Device Authorization flow, but the plugin code must be changed to use
that flow.

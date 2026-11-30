# VEIL v0.5.1 – UI refinement update

This is the VEIL source project for the existing Android/GitHub Actions workflow. It is a source ZIP, not a prebuilt APK.

## What's included

### Home and feeds
- The Home header has only two feed tabs: **For You** and **You**, centered like Twitter and sticky while scrolling.
- The You feed contains the signed-in user's public posts, with **All**, post-alias and **Without alias** filters.
- Feed posts render as a continuous, Instagram-style vertical stream rather than separate rounded post cards.
- Removed the "Recommended for you" section heading. Feed ranking still places Interested posts first, followed creators next, and other eligible posts after them.
- Reels remain in the dedicated Reels screen and are excluded from For You and You.

### Posts and interactions
- Public and private posts; private posts display the author as Unknown.
- Primary Space post-level aliases; Secondary Space posts use that space's profile name.
- A single **Media** menu for photo/video gallery selection, Camera Photo and Camera Video while creating a post. Public/Private remains beside it.
- Public posts expire after 30 days. Private posts use the selected expiry.
- Like, comment, impressions, share and icon-only Save actions are arranged in one horizontal row below each post; labels are icons only (counts remain where applicable).
- Follow/Following and Interested/Not interested controls appear beside eligible post authors. Follower counts are shown on public profile pages, not beside post usernames.
- Saved Posts are available from Settings.

### Comments and replies
- The comments sheet and comment rows have a cleaner Instagram-style layout. The comment composer has Public/Private scope only when commenting from a different identity on another user's post. The post owner commenting from the same space is shown as **Poster**, with the post's scope.
- A random display name and color are generated once per user per post and saved in `posts/{postId}/comment_identities/{uid}`. Later comments and replies reuse the same identity and the scope selected on that user's first comment on that post.
- A same-space commenter sees a **You** marker on their own random-name comments. That marker is not shown when the same comment is viewed from another space.
- A same-account comment made from a different space is not displayed as Poster; it uses that space's comment identity.
- Public comment names link to the commenter's public-post view in the comment author's own space; private names are not links. Comment alias and Owner/Public/Private labels are removed from the comment display.
- Reply composers open inline below the comment/reply instead of using prompt dialogs. The comment sheet can be dismissed by dragging its handle down.
- Comment likes and the existing private-comment OTM entry points remain present.

### Secondary Space and Messages
- Secondary Space creation requires a profile name and PIN.
- The profile name can later be changed from Secondary Space Settings; the change is synced to the profile directory.
- Messages are available only from Secondary Space Settings.
- Search profile names, start one-to-one conversations (including self-chat), send text or image messages, and receive message updates through Firestore listeners.
- Search results and the search field are cleared when a profile is selected and whenever the Messages screen is reopened.

### Stories, Reels, settings and cleanup
- Stories use one **Media** menu for photo/video gallery selection, Camera Photo and Camera Video. Stories have no alias or expiry controls; the story uses the current space profile name and expires after 24 hours. Video stories are limited to 15 seconds and 10 MB. Public story usernames link to the matching profile/posts page.
- Reels are created explicitly and appear only in the dedicated Reels screen.
- Secondary Space Settings hides the profile header, offers Change profile name as a menu item, retains Logout and Exit Secondary Space, and places Username last. Settings includes Saved Posts, Secondary Space, Messages (Secondary Space only), Help, About, Blocked, Privacy & Security and Deleted Media Queue.
- Expired posts/stories/Reels are removed from Firestore by the app's cleanup flow where permissions allow. Post cleanup also removes comment identity documents, comments, replies and likes.
- Cloudinary assets are queued for manual deletion. Firestore deletion does **not** permanently delete the corresponding Cloudinary asset; use Settings → Deleted Media Queue and delete the listed public IDs in Cloudinary.

## IMPORTANT: publish the demo Firestore rules

The root `firestore.rules` file is intentionally a simple demo rule set:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

This allows every authenticated test account to read and write every Firestore document. It is deliberately broad to remove the permission-denied failures caused by restrictive/schema-mismatched rules during this demo. **It is not safe for production or real private user data.**

A new APK does not publish Firestore rules. You must separately:
1. Open Firebase Console for project **`veil-test-d78b4`**.
2. Open **Firestore Database → Rules**.
3. Replace the editor contents with the full contents of this ZIP's `firestore.rules` file.
4. Click **Publish** and wait for confirmation.
5. Confirm Authentication is enabled and sign in to the app with a test account.

The included `google-services.json` and the web Firebase configuration both point to `veil-test-d78b4`; the Android package is `com.veil.social`.

If Messages still reports `Missing or insufficient permissions` after publishing these exact rules, the remaining likely causes are that the app is connected to a different Firebase project, the user is not authenticated, or the rules were not published to the Firestore database used by the app. The error cannot be fixed by rebuilding the APK alone because Firestore rules are server-side.

## Build and install
1. Extract this ZIP.
2. Replace the files in your existing GitHub repository with the extracted project contents, preserving folder paths, especially `.github/workflows/build-apk.yml`.
3. Commit and push.
4. Open GitHub Actions, wait for the Android workflow to finish, and download its APK artifact.
5. Install the new APK over the existing VEIL test app.

## Verification status and limitations
- Inline JavaScript extracted from `www/index.html` passed `node --check` syntax validation in this build session.
- ZIP integrity and expected project files are checked before delivery.
- This environment cannot publish rules to your Firebase project or sign in to your accounts. The new rules are included but **not deployed**.
- Cross-account messaging, self-chat, camera hardware capture, Cloudinary uploads and the complete comment flow have not been live-tested on your Android phone. The code paths are included; please run the test checklist after deployment.
- The demo rules intentionally remove Firestore access restrictions. Do not use this setup for production.
- Cloudinary permanent deletion still requires a trusted server-side operation or manual deletion. Never put the Cloudinary API Secret in the app or GitHub repository.
- Secondary Space PIN verifiers and IDs remain device-local in this prototype; this is not a production security boundary.

## Test checklist
1. Publish `firestore.rules` to `veil-test-d78b4` before opening the new APK.
2. Sign in; check For You and You are the only Home feed tabs.
3. Create a public post with an alias and another without an alias; verify the You tab filters both correctly.
4. Confirm Home tabs stay centered and visible while scrolling. Test the single Media menu for post and story gallery photos/videos and both camera options. Story video capture/gallery playback should be tested on-device.
5. Like, follow, mark Interested, comment, save, share and open impressions on a post.
6. On another user's post, choose Public for your first comment. Add another comment and a reply later; confirm the same random name/color and scope persist. Repeat with a second test account and Private scope.
7. Comment on your own post from the same space (Poster), then switch spaces and check the comment is shown with the stored random name rather than falsely presenting the other space as Poster.
8. Drag the Comments sheet handle down to close it; reply under a comment and verify the reply field is inline.
9. Create a Secondary Space with a profile name, change that name in Settings, then open Messages, search a profile and send/receive messages between two signed-in test accounts.
10. Check Saved Posts and the Deleted Media Queue. Open a story username and confirm it opens the correct space profile. From Secondary Space, open a Primary post username and confirm Primary posts and follower/following counts are shown.

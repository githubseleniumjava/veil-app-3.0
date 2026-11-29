3.6 changes are yet to be updated in this readme file

# VEIL v0.3.4 – source update

This package updates the VEIL prototype source. It is not a generated APK.

## Changes in v0.3.4

### Posts and Reels
- Normal posts have one **Add Media (Photos & Videos)** picker.
- The picker supports selecting multiple photos and videos together for one normal post.
- A normal post is stored in the `posts` collection and appears in the normal feed only.
- A Reel must be created explicitly using **Upload Reel** from the Reels screen.
- Reels are stored separately in the `reels` collection and appear in the Reels screen only; they do not appear in the normal feed.
- Reel upload accepts one video up to 5 seconds. The client currently enforces the 5-second and 8 MB limits; this is not server-side transcoding or validation.
- Photo uploads use `veil_photos_test`; video uploads use `veil_videos_test` through Cloudinary's image/video upload endpoints.

### Extra Space
- Creating an Extra Space requires choosing a profile name and a PIN.
- The chosen name is stored against that specific Extra Space identity, displayed on its Settings screen above follower/following counts, and used as its post/story identity.
- The primary space keeps its separate VEIL Identity and post-level alias. Composer/story values are reset when switching spaces.
- Incorrect PIN attempts remain silent and leave the entrance screen in place. A matching PIN opens its associated Extra Space.
- Extra Space message search looks up profile names. Selecting any matching profile starts a one-to-one conversation; the user's own profile can also be selected for a self-conversation.

### Comments and navigation
- Replies have independent Public/Private visibility, Like and Reply actions.
- A public reply can be made to a private comment; reply visibility is selected independently from the parent comment.
- Tapping Settings while already on Settings returns to the previous screen.
- The universal Extra Space entrance retains visible placeholders and named buttons.

## Required Firebase step

Before testing, publish the included `firestore.rules` in Firebase Console → Firestore Database → Rules. The rules include access for the separate `reels` collection, Extra Space profile search, Extra Space threads/messages, and reply likes. Review the rules in the Firebase Rules Playground and test with separate accounts before any public deployment.

## Cloudinary configuration

The source expects the existing VEIL Cloudinary cloud name and these unsigned upload presets:
- `veil_photos_test` for images
- `veil_videos_test` for videos

The video preset must be an Upload preset. The app uses Cloudinary's `/video/upload` endpoint. Never put the Cloudinary API Secret in this client app or in GitHub. Unsigned presets can be abused; this setup is for testing, not production.

## Build on GitHub

1. Extract the ZIP.
2. Upload/replace the extracted files in the existing GitHub repository, preserving their paths, including `.github/workflows/build-apk.yml`.
3. Commit the changes.
4. Open GitHub Actions and wait for the Android build workflow to finish.
5. Download the APK from the workflow Artifacts and install it over the existing test app.

Keep the existing app data while testing Extra Space PINs; the PIN verifiers are stored locally on the device.

## Verification and limitations

- The inline JavaScript passed `node --check` syntax validation.
- The ZIP archive integrity was checked after packaging.
- This environment did not build an APK or run the app on a physical Android device.
- Firebase rules were updated in this source package but were not deployed or exercised against the live project here.
- Cloudinary uploads and cross-account messaging were not live-tested.
- Extra Space PIN verifiers and space IDs remain device-local. This prototype does not yet provide a server-enforced, cross-device Extra Space security boundary. Do not treat it as a secure vault or deploy it publicly without a backend security redesign and independent testing.
- Cloudinary permanent deletion still requires a trusted server-side operation or manual deletion; deleting a Firestore document does not delete the Cloudinary asset.

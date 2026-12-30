# Online help documentation review

**Status:** Draft documentation; image upload and publication review pending.

## What changed

- New customer-facing guides:
  - `online/creator-profile.mdx`
  - `online/share-costume.mdx`
  - `online/measurement-requests.mdx`
- Added an **Online features** group to the Manual navigation.
- Updated online/offline sharing distinctions and linked the guides from:
  - `getting-started/share-and-export.mdx`
  - `interface/menu-bar.mdx`
  - `interface/costume-files.mdx`
  - `avatar/body-measurements.mdx`
- Updated `AGENTS.md` to enforce evergreen, version-free customer help.
- Removed outdated version-number banners from each edited customer-facing page. No new customer-facing version numbers were added.
- Kept **File → Publish Costume** (offline editable bundle) separate from **File → Share Costume...** (hosted Viewer preview).

## Screenshot assets — upload still required

Three source screenshots were supplied by the owner and cropped to the dialog windows only, preserving text and controls. Exact destination paths:

- `images/online/creator-profile-dialog.webp`
- `images/online/share-costume-dialog.webp`
- `images/online/measurement-requests-dialog.webp`

These files are packaged in `Armorsmith_Online_Help_Screenshots.zip` in the conversation. Upload the three files to **this PR's branch**, not `main`. The new MDX pages reference the final paths already. Until uploaded, those references will not render correctly. This is a draft PR for that reason.

## Evidence and accuracy

- Read-only source inspection from the Armorsmith working tree:
  - `UI/Armorsmith_QT_x86.ui` for **Settings → Profile**, **File → Share Costume...**, and **Avatar → Request Measurements…**.
  - `Code/FE/EditProfile.cpp` and `CreatorProfileSync.cpp` for editing, account sync, visibility, and conflict review.
  - `Code/FE/ShareCostumeDialog.cpp` for quality/material/avatar/pattern settings, creator attribution, online Viewer link and share management.
  - `Code/FE/MeasurementRequests.cpp` for presets, request link, statuses, copying, opening the returned avatar, and deletion.
- Creator-supplied full-window screenshots show the active dialogs. The cropped images do not alter the visible workflow.
- The source connector is read-only and was not used to build, run, or control the app.

## Pre-merge verification

- [ ] Upload all three cropped WebP files to the PR branch's `images/online/` directory.
- [ ] Verify the screenshots appear in the rendered guide.
- [ ] Confirm a user can sign in, save/sync a Creator Profile, switch public visibility, and resolve an online/local difference.
- [ ] Confirm a share publishes to the Viewer with the selected quality, painting, avatar, pattern/watermark, and attribution settings; test Copy Link, Open Viewer, Replace Costume, Extend Expiration, Stop Sharing.
- [ ] Verify the viewer preview does not include the editable full-resolution costume file. Confirm privacy wording against the shipping service.
- [ ] Confirm a Measurement Request for each body region, copy/reuse the invitation link, completion status, opening the avatar, and deletion.
- [ ] Run repository tests and Mintlify CLI validation and broken-link checks according to `AGENTS.md`.
- [ ] Review rendered text and image display at desktop and narrow widths.
- [ ] Obtain owner publication approval. Merge to `main` can trigger a live deployment.

This PR is not a published release, and the new online instructions are not proof that every server-side service works end-to-end.

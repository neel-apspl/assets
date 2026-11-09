# Aqua assets (public)

Public image host for the Aqua content system. Zoho Social imports approved post images from here
(`ZohoSocial_uploadSocialMediaFromUrl`), which removes the manual media-library step.

- `social/YYYY-MM/<POST-ID>_<n>.png`: images for posts Neel has **approved**. Nothing unapproved goes here.
- Files are public as soon as they are pushed. Don't put drafts, client names, faces or anything private here.
- Raw link pattern: `https://raw.githubusercontent.com/neel-apspl/assets/main/social/YYYY-MM/<file>.png`
- Managed by the Aqua content system (see `05_Run_Procedures.md` §6). Old files can be cleared any time after the post is live.

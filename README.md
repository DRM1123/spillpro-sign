# spillpro-sign

The public signing page for Spill PRO's Responsible Party Authorization. Static: `index.html` plus
`form.js`, which is generated from the app repo (`pro-spill-ops/supabase/functions/_shared/authorizationForm.ts`)
by `node scripts/build_sign_page.mjs` there. Edit the form in the app repo, rebuild, commit here.

No data lives here. The page asks Spill PRO's server for the form by the token in the link and posts
the signature back to it.

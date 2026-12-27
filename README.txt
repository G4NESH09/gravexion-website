Gravexion public website
Deploy free: Cloudflare Pages -> Create -> Upload assets -> upload this folder/zip.
All download buttons (header, hero, CTA, footer) auto-update href + version label
(versionName and versionCode, e.g. "Download v3.16 (31)") from Admin -> App Update
(Supabase settings.app_update). Nothing about the version is hardcoded.
Page content is editable from Admin -> Website tab (Supabase settings.website_content), no redeploy needed.
Reviews section merges approved rows from the Supabase product_reviews table
(display_name, rating, review_text) with settings.website_reviews; if there are
none, it shows a "Reviews coming soon" empty state. No fake reviews.

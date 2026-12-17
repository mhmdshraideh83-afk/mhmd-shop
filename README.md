# MHMD SHOP

Arabic, RTL storefront prototype backed by Supabase.

## Admin setup

1. Serve this folder from a web server (GitHub Pages works) or open `index.html` while online.
2. Open **إدارة المتجر** in the footer, or go directly to `admin.html`.
3. Sign in with `mhmdshraideh83@gmail.com`. Use **نسيت كلمة المرور؟** if you need a reset link, then choose a private password on the reset form.
4. Add, edit, and delete products. Choose an image from the device or open the camera; images are uploaded to the existing Supabase Storage bucket.

Passwords are entered directly into Supabase Auth and are not stored in this repository. The browser uses only the Supabase publishable key; no service-role key is included. The admin account is restricted by existing Supabase row-level security to the authorized email.

## Notes

- The existing Supabase project already has the `arc_archive_products_v1` product table and an RLS policy for the admin email.
- Product management uses the existing archive catalog table. This does not change the existing order tables.
- Order tracking remains a display-only demo until it is connected to the store's order lookup workflow.
- Internet access is needed for Supabase Auth, the product catalog, Google Fonts, and the Supabase client CDN.


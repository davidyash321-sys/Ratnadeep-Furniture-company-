# Ratnadeep Furniture ERP

Mobile-first Progressive Web App starter for furniture business management.

## Included modules
- Dashboard
- Customers and suppliers
- Stock / inventory
- Sales and purchases
- Furniture production jobs
- Expenses
- Supabase email/password authentication
- Role model: admin, manager, staff
- PWA manifest and service worker for installable mobile web app

## Important status
This is a working starter foundation, not a finished production ERP. It provides basic record entry/listing and database access. Advanced billing/PDF invoices, GST, barcode, stock ledger, payroll, detailed production routing, backups, audit controls and offline data synchronization still need implementation and testing before business-critical use.

## Setup using a phone
1. Open your GitHub repository in Chrome.
2. Upload all files and folders from this project ZIP. Keep the folder structure.
3. Create a free Supabase project at https://supabase.com and open **SQL Editor**.
4. Copy all of `supabase/schema.sql` into SQL Editor and run it.
5. In Supabase **Project Settings → API**, copy the Project URL and anon/public key.
6. Edit `config.js` in GitHub and replace:
   - `PASTE_SUPABASE_PROJECT_URL`
   - `PASTE_SUPABASE_ANON_PUBLIC_KEY`
   Never use the `service_role` key in a browser app.
7. In Supabase **Authentication → Users**, create your first user.
8. Copy that user's UUID. In SQL Editor run:
   ```sql
   insert into public.user_profiles (id, full_name, role)
   values ('PASTE_AUTH_USER_UUID', 'Business Admin', 'admin');
   ```
9. Deploy the repository with GitHub Pages (Settings → Pages → deploy from `main` branch, root). Wait for the published URL.
10. Open the URL on your phone and sign in. Use browser menu → **Add to Home screen**.

## Multi-user access
Create each employee's login under Supabase Authentication → Users. Add a matching row in `user_profiles` with role `staff` or `manager`. Admin can manage profiles. Staff can read/add records; managers/admin can update/delete. Review and test access policies before using real customer or financial data.

## Hosting: cloud and local
- Cloud: GitHub Pages can host the static app; Supabase provides cloud authentication/database.
- Local: download the repository and serve it on a local network using a local static web server. The cloud database still requires internet. A fully offline/local multi-user server and synchronization are not included in this starter.

## Production workflow
The current Production module records jobs and status. It does not yet calculate cutting lists, material consumption, labour, machine routing or job costing.

## Safety and backups
- Do not upload private customer data, passwords, API service keys or bank details to GitHub.
- The anon/public key is intended for browser use only when Row Level Security is correctly configured.
- Enable Supabase backups appropriate to your plan and export/test recovery regularly.
- Test with sample data before business use.

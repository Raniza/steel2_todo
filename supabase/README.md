# Supabase user management

## 1. Add the NIK column

Open the Supabase Dashboard SQL Editor, paste and run [`sql/add_nik.sql`](./sql/add_nik.sql).
The migration normalizes NIK values to uppercase and enforces uniqueness. Existing profiles
remain nullable so current rows are not changed without their real NIK values.

Before using NIK login, populate the NIK for each existing profile in the SQL Editor, for
example:

```sql
update public.profiles
set nik = 'NIK_USER'
where id = 'AUTH_USER_ID';
```

Replace both values with the actual NIK and matching Auth user UUID. Do not reuse NIK values.

Run [`sql/todo_access_controls.sql`](./sql/todo_access_controls.sql) in the SQL Editor as well.
It enforces status and due-date change permissions in the database and restricts revision-log
reads to managers, supervisors, and the assigned PIC.

## 2. Configure Edge Function secrets

In Supabase Dashboard, open **Edge Functions → Secrets**. Supabase provides
`SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY` automatically.
If you are using the newer API keys, add these custom secrets instead (custom names must
not start with `SUPABASE_`):

- `APP_SUPABASE_SECRET_KEY`: project secret key; server-side only.
- `APP_SUPABASE_PUBLISHABLE_KEY`: the project's publishable key, the same public key used by the app.

Never put `APP_SUPABASE_SECRET_KEY` or a service-role key in the desktop app's `.env`.

## 3. Deploy the functions

From the project root in PowerShell, authenticate and link the Supabase project, then deploy:

```powershell
npx.cmd supabase login
npx.cmd supabase link --project-ref YOUR_PROJECT_REF
npx.cmd supabase functions deploy sign-in-with-nik
npx.cmd supabase functions deploy create-user
```

The `sign-in-with-nik` function is public because users need to sign in before they have a
session. It returns a generic error for unknown NIK/password combinations. The `create-user`
function verifies the caller's Auth session and checks their `profiles.role` on the server:
supervisors can create staff; managers can create staff or supervisors.

New users are created with a confirmed email. Their initial password is their NIK in
uppercase; their email remains the password-recovery address and NIK is their login identifier.
The **Log** menu displays due-date revision history (the existing `todo_due_date_logs` data).

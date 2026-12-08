# Accounts and sending songs between devices

Localify works with no account, and songs can be sent with a code without any of this setup
(**Settings → Account & Transfer → Show a Code**). Accounts are optional and add an inbox for when the other device is off: someone who signs in on their phone and
their PC can send MP3s from one to the other in **Settings → Account & Transfer**.

- **Direct first.** If the other device has Localify open and is signed in, the song goes
  straight from one device to the other (WebRTC). Nothing is stored on a server.
- **Inbox as a fallback.** If the other device isn't online, or a direct link can't be made
  (some mobile networks block it), the song is uploaded to that account's private inbox. The
  next device that opens Localify collects it, adds it to its library (folder "Received") and
  deletes the cloud copy. Phones don't collect from the inbox automatically unless the switch is
  turned on, so songs meant for the PC aren't picked up by another phone first.
- Neither needs Wi-Fi all the time. Playing music stays fully offline. Sending needs internet
  (Wi-Fi or mobile data) on the sending device, and for a direct send on the receiving device at
  the same moment.

Accounts run on [Supabase](https://supabase.com) (free plan). Passwords are handled by Supabase
Auth, which stores only a bcrypt hash; Localify never keeps a password. Until the steps below are
done, the account part of that section stays hidden.

## One-time setup (about 15 minutes)

### 1. Create the project

1. Sign up at supabase.com and create a new project (free plan). Pick a region near your users.
2. **Project Settings → API**: copy the **Project URL** and the **anon public** key.
3. In `localify_offline_mp3_player.html`, search for `[Account]` and fill in:

   ```js
   var SUPABASE_URL = 'https://YOUR-PROJECT.supabase.co';
   var SUPABASE_ANON_KEY = 'eyJ...';
   ```

   The anon key is designed to be public. The policies in step 3 are what keep each account's
   songs private. Never put the **service_role** key in the app.

### 2. Sign-in settings

**Authentication → Sign In / Providers → Email**

- Email provider: **on**. Confirm email: **on** (stops people signing up with someone else's address).
- Minimum password length: **8** (the app also asks for 8). Turning on "leaked password
  protection" is worth it if your plan offers it.

**Authentication → URL Configuration**

- Site URL: `https://spikemendan.github.io/localify/localify_offline_mp3_player.html`
- Redirect URLs: add the same address, plus `http://localhost:8792/localify_offline_mp3_player.html`
  for local testing.

**Authentication → Emails → SMTP Settings** — needed before going public. Supabase's built-in
email sender only delivers to your own project team and only a few messages an hour, so
confirmation and password-reset emails won't reach the public without your own SMTP (for example
Resend, Postmark or Brevo, all with free tiers).

### 3. Storage bucket and privacy rules

**Storage → New bucket**: name `inbox`, **Public: off**, file size limit `50 MB`, allowed MIME
types `audio/*`.

Then open **SQL Editor** and run:

```sql
-- Each account may only see, add and delete files in its own folder: inbox/<user id>/...
create policy "inbox: read own" on storage.objects for select to authenticated
  using (bucket_id = 'inbox' and (storage.foldername(name))[1] = (select auth.uid())::text);
create policy "inbox: add own" on storage.objects for insert to authenticated
  with check (bucket_id = 'inbox' and (storage.foldername(name))[1] = (select auth.uid())::text);
create policy "inbox: delete own" on storage.objects for delete to authenticated
  using (bucket_id = 'inbox' and (storage.foldername(name))[1] = (select auth.uid())::text);

-- Devices meet on the private channel "user:<user id>"; only that account may join it.
create policy "devices: listen on own channel" on realtime.messages for select to authenticated
  using ((select realtime.topic()) = 'user:' || (select auth.uid())::text);
create policy "devices: send on own channel" on realtime.messages for insert to authenticated
  with check ((select realtime.topic()) = 'user:' || (select auth.uid())::text);

-- "Delete my account" in the app. The app empties the inbox first, then calls this.
create or replace function public.delete_my_account() returns void
  language sql security definer set search_path = ''
  as $$ delete from auth.users where id = auth.uid(); $$;
revoke all on function public.delete_my_account() from public, anon;
grant execute on function public.delete_my_account() to authenticated;
```

**Realtime → Settings**: turn **off** "Allow public access", so only private (policy-checked)
channels can be used.

### 4. Try it

1. Run the local preview (`python -m http.server 8792`) and open
   `http://localhost:8792/localify_offline_mp3_player.html`.
2. Settings → Account & Transfer → Create Account, open the email link, sign in.
3. Open the same page in a second browser (or on your phone over the deployed site), sign in
   with the same account, pick a song under **Choose Songs to Send**.
4. To try the inbox, close the receiving tab first, send, then reopen it.

Commit, open a PR and merge; the Pages workflow deploys it.

## Limits on the free plan

- Inbox: 1 GB total across all users, 50 MB per file. Files are deleted as soon as a device
  collects them, so this only fills up if songs sit uncollected. Check **Storage** now and then,
  or add a scheduled clean-up of files older than a week.
- Direct links use public STUN servers only. On networks that block peer-to-peer (some mobile
  carriers, strict office Wi-Fi), sending falls back to the inbox. Adding a TURN server (for
  example from Cloudflare or Twilio) to `ICE` in the `[Account]` script would make direct sends
  work there too.
- Supabase pauses free projects after a week without any requests; the dashboard has a
  "Restore" button.

## Things to know before going public

- People could upload music they don't own the rights to. Files only sit in the inbox until the
  owner's next device collects them and are never shared between accounts, but you are still the
  host. Consider a short note in the README / terms about only sending your own files.
- Deleting an account removes the login and any songs waiting in that account's inbox. Songs
  already added to a device's library stay on that device.

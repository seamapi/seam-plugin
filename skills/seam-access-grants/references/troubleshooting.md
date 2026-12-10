# Troubleshooting

## push_data returns OK but no access code appears

1. **Space must exist** with a matching `space_key` and have a device assigned (`device_count` > 0). Create via `/spaces/create` or use Customer Portal.
2. **Guest email must be unique** — duplicates cause silent `user_identity_email_or_phone_conflict`. The API returns `ok: true` but no code is created.
3. **Check Console → Automation Runs** for detailed error messages.
4. **Wait 10-30 seconds** — automations are async.

## No access_code.issued event yet

The code is scheduled but not yet programmed on the lock: its `pending_mutations` list has a `deferring_creation` or `creating` entry. This is normal for future-dated codes. Seam sends `access_code.issued` once the code is on the lock, and the lock accepts the code when `starts_at` arrives.

## access_code.failed_to_issue

Seam could not program the code on the lock by its start time. Seam keeps retrying and sends `access_code.issued` if a retry succeeds. Common causes:
- Lock is offline or disconnected
- Code slot limit reached — check `device.properties.max_active_codes_supported`
- Battery too low on the lock

## Access code not removed after delete_data

Revocation is async — the lock needs time to clear the code. The code has a `deleting` entry in `pending_mutations` until the lock confirms the removal, and then Seam sends `access_code.deleted`. Can take 5-60 seconds.

## "Invalid API key"

Check that the environment variable matches the workspace (sandbox vs production). Sandbox keys start with `seam_test`, production keys start with `seam_`.

## "Device not found"

Verify the device is connected to Seam and you're using the correct workspace. Check with `seam.devices.list()`.

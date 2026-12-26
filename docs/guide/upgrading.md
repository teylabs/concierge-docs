# Upgrading

What to change in your app when you move to a newer release. Releases not listed need no changes. The [changelog](https://github.com/teylabs/concierge/blob/main/CHANGELOG.md) has every change.

> [!NOTE]
> Concierge is pre-1.0. Minor releases may change the API until 1.0.

## To 0.20

### Four Tables Are Renamed

Four of Concierge's tables take names that say what they hold, so an app's own `memberships` or `invitations` never collides with them:

| Before 0.20 | From 0.20 |
| --- | --- |
| `memberships` | `workspace_memberships` |
| `ownerships` | `workspace_ownerships` |
| `invitations` | `member_invitations` |
| `account_statuses` | `user_statuses` |

Every other table keeps its name, including `membership_scopes`, `owner_invitations`, `support_grants`, `support_sessions` and every third-party table.

1. Run `php artisan migrate`. If you publish Concierge's migrations and want your own copy of `update_tables_to_descriptive_names`, publish again before migrating.
2. Update raw queries, `DB::table()` calls, validation rules such as `exists:invitations,id`, and RLS exception lists (`tenancy.rls.except`) that name the old tables. Code that goes through Concierge's models needs no change.

The migration renames a table only when it has Concierge's columns, and keeps its rows, keys and foreign keys. An app's own table under an old name is left alone. When one of the new names is already taken, it refuses and renames nothing: rename or drop that table, then migrate again.

### Smaller Changes

- Security mail says what changed in one line and when in the next ("When: Mon, Dec 21, 2026 9:00 AM EST."), in the person's time zone. Tests that match the old first line should expect the [new two lines](/features/mail#security-mail).
- **0.20.7:** a migration your app published runs in place of the package's copy. Before, both ran, so `migrate` failed on duplicate tables after `vendor:publish --tag=concierge-migrations`. Publish only before a migration has run, never after: Laravel treats a copy published later as a new migration. An app migration named like one of Concierge's now stands in for it, so rename any you have. See [Installation](/guide/installation#migrations).
- The published `config/concierge.php` reads `CONCIERGE_OWNERS` only when it is a string; any other value reads as no owners. Apps that published the config can copy the new `owners` line from [Configuration](/reference/configuration#owners), and drop any `(string)` cast they added.

## To 0.19

Membership and security mail arrive, off by default: nothing is sent until you turn on `notifications.membership` or `notifications.security`. With a published `config/concierge.php`, add the `notifications` block. See [Membership and Security Mail](/features/mail).

- **0.19.1:** security mail sends two-factor turned on as `two_factor_confirmed`. If your app matched on `two_factor_enabled`, match on `two_factor_confirmed` too.
- **0.19.2:** to have Concierge refuse rows your code wrote without a workspace instead of filling them, call `Rls::stamp('media', shared: [...], fill: false)` in a migration of your own. See [Tables Your Code Doesn't Stamp](/features/tenancy#tables-your-code-doesn-t-stamp).
- **0.19.4:** run your delete-account action in a database transaction. Concierge locks the user row while it ends the member's memberships. See [Deleting an Account](/features/account-security#deleting-an-account).
- **0.19.5:** a job that isn't tenant-aware, run synchronously inside `inWorkspace()`, no longer sees the workspace. Mark it `TenantAware` if it relied on that.

## To 0.18

- New optional packages: [spatie/laravel-multitenancy](/features/tenancy#queued-jobs-and-spatie-multitenancy), [spatie/laravel-activitylog](/features/audit-trail) and laravel/pennant. Nothing changes until you install them.
- With RLS on, run `php artisan migrate` on the admin connection. It stamps `media` and `activity_log` if they exist. Seeders and imports that write those tables then run inside `Concierge::inWorkspace()`. Backfill `workspace_id` on rows that existed before, of types that aren't shared.
- Deleting a workspace owner's account is refused. Transfer ownership first, and call [`Concierge::assertCanDeleteAccount()`](/features/account-security#deleting-an-account) in your delete-account action.
- Starter kit apps: nothing changes until the kit switches its tasks and job handler to Concierge's.

## From 0.9

Nothing to do. An app that already uses concierge has its own `config/concierge.php`, so it counts as set up and behaves as before. `concierge:install` on such an app reads its mode and models from the config, reports what is in place, and changes nothing it finds set up.

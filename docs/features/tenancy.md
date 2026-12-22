# Tenancy and Row-Level Security

Concierge can run code inside one workspace, and PostgreSQL row-level security (RLS) can then show and accept only that workspace's rows. RLS is a second lock under your own workspace scoping: it is off by default, and a no-op on other databases.

## Running Code in a Workspace

For your own workspace routes, the `concierge.workspace` middleware group sets the session's current workspace, checks `concierge.member`, then applies `concierge.rls`. It runs ahead of route-model binding, so a bound record is looked up inside the workspace's RLS transaction, and a non-member is refused before any lookup.

Outside HTTP (a job, a command, a seeder), run code with `Concierge::inWorkspace()`. It takes a workspace or a workspace id:

```php
use Tey\Concierge\Facades\Concierge;

Concierge::inWorkspace($workspaceId, function () {
    Note::create(['body' => 'Imported']);
});
```

Pass a block closure. A job dispatched from an arrow function is queued only after the workspace is left, so when the callback returns a pending dispatch, chain or batch, `inWorkspace()` dispatches it inside the workspace, returns `null` and logs a warning.

`Concierge::switchTo($user, $workspace)` switches the session's workspace, and refuses anyone who isn't an active member with an `AuthorizationException`. `Concierge::workspacesOf($user)` lists a user's workspaces for a switcher.

## Turning RLS On

RLS needs two database logins: an owner that migrates and owns the tables, and a runtime role the app queries as. The runtime role must not be a superuser, have `BYPASSRLS` or own a table, since any of those turns the policies off for it. On a managed host, the login you are given is the owner, and it needs `CREATEROLE`.

1. Add two connections in `config/database.php`: the default one as the runtime role, and `owner` as the owner. Point Concierge at them:

    ```php
    // config/concierge.php
    'tenancy' => [
        'rls' => [
            'enabled' => true,
            'admin_connection' => 'owner',
        ],
    ],
    ```

2. Make the runtime role. It gets no `BYPASSRLS`, and is granted every table the owner can grant, including tables made later:

    ```bash
    DB_RUNTIME_PASSWORD=… php artisan concierge:rls:role app_runtime --database=owner
    ```

3. Migrate as the owner, with `php artisan migrate --database=owner`. Protect each of your workspace tables in its migration:

    ```php
    use Tey\Concierge\Tenancy\Rls;

    Rls::protect('notes');
    ```

4. Check it before going live, in your deploy steps:

    ```bash
    php artisan concierge:rls:check --require
    ```

Inside `concierge.rls`, `inWorkspace()` or `Rls::within($id, ...)`, the transaction carries the workspace id, and protected tables show and accept only that workspace's rows. Outside them, a protected table shows nothing.

Concierge's own tables (`workspace_memberships`, `membership_scopes`, `workspace_ownerships`, `member_invitations`, `owner_invitations`, `support_grants` and `support_sessions`), and Spatie's role tables when its team key is `workspace_id`, are never protected or reported. Concierge reads them before a workspace is set, or with none at all. List tables you leave open on purpose in `tenancy.rls.except`.

## Tables Your Code Doesn't Stamp

Some tables are written by packages that know nothing of workspaces, such as Spatie's `media` and `activity_log`. `Rls::stamp()` makes them workspace tables:

```php
use Tey\Concierge\Tenancy\Rls;

Rls::stamp('media', shared: [null, 'user'], typeColumn: 'model_type');
```

It adds a nullable `workspace_id` column, a trigger that fills it on insert from the transaction's workspace, and the policy. A row written outside a workspace is refused with `workspace_required`, so seed and import inside `inWorkspace()`.

- `shared` lists the types that belong to no workspace, such as a person's avatar: morph types in the type column, and `null` for a row with no type. The trigger leaves them as written, and every workspace sees them while their `workspace_id` is null. Without `shared`, every row belongs to a workspace.
- `fill: false` stops the trigger from filling an empty `workspace_id`. Use it when your code stamps the rows itself, such as a media model that copies `workspace_id` from its owner. A row written without one, for a record the current workspace can't see, is then refused instead of taking the wrong workspace. Available from 0.19.2.
- Rows already in the table keep a null `workspace_id`. A row whose type isn't shared is shown to no workspace until you fill its `workspace_id` in a migration, from the record it belongs to.

Call `Rls::stamp()` again in a migration of yours to change a table Concierge already stamped. `Rls::unstamp()` reverses it in a migration's `down()`, and keeps the column.

### The Tenant Tables

With RLS on, Concierge's own migration stamps the tables in `tenancy.rls.tenant_tables` that exist:

```php
// config/concierge.php
'tenancy' => [
    'rls' => [
        'tenant_tables' => [
            'media' => ['type_column' => 'model_type'],
            'activity_log' => ['type_column' => 'subject_type'],
        ],
    ],
],
```

The user model's rows, and rows with no type, are shared, unless an entry lists its own `shared`. A table that doesn't exist yet when the migration runs is skipped. `concierge:rls:check` then fails once it exists without a `workspace_id` column, until a migration of yours calls `Rls::stamp()`.

## What the Check Reports

`php artisan concierge:rls:check` is read-only, and exits 1 on any problem. It fails when:

- the runtime connection isn't PostgreSQL;
- the runtime role is a superuser, has `BYPASSRLS` or owns a table;
- a workspace table is unprotected or not granted to the runtime role;
- a table in `tenancy.rls.tenant_tables` exists without a `workspace_id` column;
- RLS is off, with `--require`.

A table that already has a `workspace_id` column and no policy is reported as an unprotected workspace table. `--json` returns `{outcome, connection, role, problems}`, with the outcome `ready`, `failed`, `skipped` (RLS off) or `off` (RLS off with `--require`).

## Queued Jobs and Spatie Multitenancy

With [spatie/laravel-multitenancy](https://spatie.be/docs/laravel-multitenancy) installed, your workspace model can be its tenant. Implement `IsTenant` with Spatie's `ImplementsTenant` and `UsesMultitenancyConfig` traits, name the model in `multitenancy.tenant_model`, and add Concierge's switch tasks:

```php
// config/multitenancy.php
'switch_tenant_tasks' => [
    Tey\Concierge\Tenancy\Tasks\ConciergeContextTask::class,
    Tey\Concierge\Tenancy\Tasks\FlushFeatureCacheTask::class,
],
```

- `ConciergeContextTask` makes the current tenant Concierge's current workspace and permission team.
- `FlushFeatureCacheTask` flushes [Laravel Pennant](https://laravel.com/docs/pennant)'s results when the workspace changes, except under Pennant's `array` store.

`inWorkspace()` then also makes the workspace the current tenant, through the tenant's `execute()`. It enters the workspace once, so a job that isn't tenant-aware, run synchronously inside, sees neither the workspace nor the permission team. Both come back once the job ends.

With RLS on, Concierge binds `Tey\Concierge\Tenancy\RlsQueuedHandler` as the queue's job runner:

- A tenant-aware job, by Spatie's own rules (`TenantAware`, `tenant_aware_jobs` or `queues_are_tenant_aware_by_default`), runs in one transaction carrying its workspace id. With a Spatie tenant model, the workspace comes only from Spatie's current tenant. A job with no tenant fails with `rls_workspace_required` before it starts.
- Any other job runs with no workspace, even when dispatched synchronously inside one, so protected tables show it nothing. Mark a job `TenantAware` when it needs the workspace.

An app without a Spatie tenant model uses Concierge's current workspace instead. A starter kit app keeps the kit's tasks and handler until it moves to these.

## Backups and Restores

The runtime role can't take a full backup: `pg_dump` as that role sees only the rows of the workspace its transaction carries, which is none. Give backups their own login, used only by the backup tool and never by the app:

```sql
create role app_backup login bypassrls password '…';
grant pg_read_all_data to app_backup;
```

`BYPASSRLS` needs a superuser or, on PostgreSQL 16 and later, a login with `CREATEROLE` that has `BYPASSRLS` itself. A managed host's own snapshots don't need this role. Keep the backup login out of the app's `.env`.

To restore onto a new server:

1. Restore as the owner, without the old server's owners and grants: `pg_restore --no-owner --no-acl --role=app_owner -d app backup.dump`.
2. Make the runtime role again, which also grants it the restored tables: `php artisan concierge:rls:role app_runtime --database=owner`.
3. Run `php artisan concierge:rls:check --require`.
4. Check a real workspace page as a member, not only `/up`. A missing role or grant shows up as empty pages, not as an error.
5. Restore the file storage (the bucket behind `media`) under the same keys, so stored paths still resolve.

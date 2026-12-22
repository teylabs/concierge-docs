# Audit Trail

With [spatie/laravel-activitylog](https://spatie.be/docs/laravel-activitylog) installed and its table migrated, Concierge records its events, and every sign-in and sign-out, in the `concierge` log. It is on by default once the package is there.

## What It Records

- Concierge's [events](/reference/actions-and-events#events): invitations, roles, memberships, ownership, support access and sessions, and the app-wide user events.
- Every sign-in and sign-out.

Each activity's description and event are the event's name in snake case, such as `membership_removed` or `signed_in`. Its properties are the event's fields. Its causer is the actor: the operator, else the user.

Read it like any other activity log:

```php
use Spatie\Activitylog\Models\Activity;

Activity::inLog('concierge')->latest()->get();
```

## Workspaces and RLS

A workspace's event is written inside that workspace, with its `workspace_id` when `activity_log` is [stamped](/features/tenancy#tables-your-code-doesn-t-stamp). Concierge stamps `activity_log` itself when RLS is on and the table exists.

A sign-in or sign-out has the user as its subject and belongs to no workspace. It is written only while `activity_log` is not stamped, since every workspace could read it there. Once the table is stamped, [signed-in devices](/features/account-security#signed-in-devices) keep that record instead.

## Deleted Actors

When the actor no longer exists, such as a member deleting their own account, the activity is written with no causer, and their id stays in the properties.

## Turning It Off

```php
// config/concierge.php
'audit' => [
    'enabled' => false,
],
```

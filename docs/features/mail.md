# Membership and Security Mail

Concierge can tell people when their place in a workspace changes, and when anything changes how they sign in. Both are off by default, so an app that upgrades sends nothing new.

```php
// config/concierge.php
'notifications' => [
    'membership' => true,
    'security' => true,
],
```

Each mail is a queued Laravel notification built on `MailMessage`, so your mail layout and markdown theme apply. `toArray()` serves a database or inbox channel. Every notification is in `Tey\Concierge\Notifications`.

## Membership Mail

The person a change is about hears of it, unless they made it themselves:

| Notification | Sent when | Category |
| --- | --- | --- |
| `MemberRolesChangedNotification` | Their roles changed | `membership` |
| `MembershipRemovedNotification` | They were removed | `membership` |
| `MembershipSuspendedNotification` | They were suspended, with the reason if one was given | `membership` |
| `MembershipReinstatedNotification` | They were reinstated | `membership` |
| `OwnershipTransferredNotification` | Ownership moved to or from them | `membership` |
| `InvitationAcceptedNotification` | Someone accepted their invitation; sent to the inviter, for workspace and app-wide invitations alike | `people` |

## Security Mail

A person hears of every change to how they sign in, whoever made it, with when and from where (browser, system and the network's /24 or /48). It is one `SecurityNoticeNotification`, with a `kind`:

| Kind | Sent when |
| --- | --- |
| `password_changed` | Their password changed, however it was set. A first password set from a live `SetPasswordNotification` welcome link sends nothing. |
| `email_changed` | Their email address changed. Sent to the old address. |
| `two_factor_confirmed` | Two-factor was turned on: when confirmed, if Fortify asks for confirmation |
| `two_factor_disabled` | Two-factor was turned off |
| `recovery_codes_regenerated` | New recovery codes were made |
| `passkey_added`, `passkey_removed` | A passkey was added or removed ([laravel/passkeys](https://github.com/laravel/passkeys)) |
| `device_signed_out` | A device was signed out through `Concierge::signOutDevice()` |
| `other_devices_signed_out` | Other devices were signed out through `Concierge::signOutOtherDevices()` |

The kinds are the starter kit's `SecurityNotice` types, so an app moving from the kit's notices keeps its keys. Before 0.19.1, two-factor turned on was sent as `two_factor_enabled`; that name is still accepted.

The mail says what changed in one line and when in the next:

```text
Two-factor authentication was turned on.
When: Mon, Dec 21, 2026 9:00 AM EST.
```

The time is shown in the person's own `timezone` attribute when PHP knows the zone, aliases included. Otherwise it uses their current workspace's `timezone` from `Concierge::mailSenderUsing()` (the workspace in context, or the one the session last worked in), else `app.timezone`. It always ends with the zone's abbreviation. A user model with no `timezone` attribute is fine, even with strict models.

Security mail is in the locked `security` category: it always goes by mail, as well as any channels your [preferences](#choosing-channels) pick. It works with membership off, so a local-login-only app can send it too.

## Sending as the Workspace

`Concierge::mailSenderUsing()` sends a workspace's mail as that workspace. Return a `MailIdentity`, or `null` for the app's mail defaults:

```php
// app/Providers/AppServiceProvider.php → boot()
use App\Models\Workspace;
use Tey\Concierge\Facades\Concierge;
use Tey\Concierge\Support\MailIdentity;

Concierge::mailSenderUsing(fn (Workspace $workspace) => new MailIdentity(
    fromAddress: 'hello@example.com',
    fromName: $workspace->name,
    replyTo: $workspace->email,
    salutation: "The {$workspace->name} team",
    timezone: $workspace->timezone,
));
```

Anything left `null` keeps the app's defaults: `config/mail.php`, and `app.timezone` for dates. Invitations use the same sender, unless `Concierge::invitationSenderUsing()` says otherwise.

## Workspace Details in Your Layout

Membership mail and workspace invitations pass the workspace's name and key to their mail view, as `$workspaceName` and `$workspaceId`. `toArray()` carries them too, as `workspace` and `workspaceId`. A published mail layout can show the workspace in the header in place of `config('app.name')`, and look up its own details, such as its mailing address, for the footer:

```blade
{{-- resources/views/vendor/mail/html/message.blade.php --}}
<x-slot:header>
<x-mail::header :url="config('app.url')">
{{ $workspaceName ?? config('app.name') }}
</x-mail::header>
</x-slot:header>
```

Both are null-safe. `$workspaceId` is null for app-wide mail, and security mail has no workspace, so it keeps the app's name.

## Choosing Channels

Without a callback, every notification goes by mail. `Concierge::notificationChannelsUsing()` lets your notification preferences pick the channels, from each notification's `notificationCategory()`:

```php
// app/Providers/AppServiceProvider.php → boot()
use Illuminate\Notifications\Notification;
use Tey\Concierge\Facades\Concierge;

Concierge::notificationChannelsUsing(
    fn (object $notifiable, Notification $notification) => $notifiable->wantsMail($notification->notificationCategory())
        ? ['mail', 'database']
        : ['database'],
);
```

`wantsMail()` stands for your own preferences. Security mail always adds mail to the channels your callback picks.

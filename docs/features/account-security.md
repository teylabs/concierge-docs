# Account Security

Concierge can require two-factor, guard sensitive routes behind a recent sign-in, keep a list of signed-in devices, and refuse to delete an account no one else could replace. [Security mail](/features/mail#security-mail) tells a person of each change to how they sign in.

## Required Two-Factor

The `concierge.two-factor` middleware sends a signed-in user without confirmed two-factor (Fortify's `two_factor_confirmed_at`) to your setup page. Turn it on and name the page's route:

```php
// config/concierge.php
'two_factor' => [
    'required' => true,
    'setup_route' => 'two-factor.setup',
    'allow' => [
        'logout', 'password.confirm', 'password.confirm.store',
        'password.confirmation', 'two-factor.*', 'verification.*',
    ],
],
```

The setup page, anything below its path and the routes in `allow` still pass. JSON requests get a 403. The middleware fails closed when the setup route is missing.

The page it turned away is kept as the intended URL, so your setup page can finish with `redirect()->intended()`. The redirect also flashes `RequireTwoFactor::REASON` (`concierge.two_factor_required`, set to `true`), so the page can say why the person was sent there:

```php
// app/Http/Controllers/TwoFactorSetupController.php → show()
use Inertia\Inertia;
use Tey\Concierge\Http\Middleware\RequireTwoFactor;

return Inertia::render('TwoFactorSetup', [
    'required' => (bool) session(RequireTwoFactor::REASON),
]);
```

Someone who registers through a member invitation is sent back to the invitation afterwards. A detour through two-factor setup then doesn't leave them outside the workspace.

## Recent Sign-In

`concierge.fresh` guards a sensitive route. It passes when the user confirmed their password, or a two-factor code your own confirm route records with `Concierge::confirmedTwoFactor($user)`, within `recent_authentication_seconds` (default Laravel's `auth.password_timeout`). Otherwise it sends them to `fresh_check_route` (default `password.confirm`) and back, with a 423 for JSON.

## Signed-In Devices

With `devices.enabled` set to `true`, Concierge keeps one row per signed-in session in `signed_in_devices`, so a person sees where they are signed in and can sign a device out. Concierge has no screens for this. Build them on three calls:

- `Concierge::devicesOf($user)` lists the user's recent devices, most recent first, each with its browser, system, network (the /24 or /48, never the full address) and when it was last seen.
- `Concierge::signOutDevice($user, $device->id)` signs one other device out.
- `Concierge::signOutOtherDevices($user)` signs out every device but this one.

Put the sign-out routes behind `concierge.fresh`.

## Deleting an Account

Concierge refuses to delete the account of an owner no one else could replace:

- app-wide, the last active owner;
- with workspaces, the owner of any workspace. Each workspace has exactly one, who transfers ownership or deletes the workspace first.

Deleting the user model is refused with a `ValidationException` on `password`, the field a starter kit's delete-account form shows errors on. Call `Concierge::assertCanDeleteAccount($user)` at the start of your delete-account action, before it confirms the password or deletes anything else, to refuse with the same message:

```php
// app/Http/Controllers/Settings/ProfileController.php → destroy()
use Illuminate\Support\Facades\DB;
use Tey\Concierge\Facades\Concierge;

Concierge::assertCanDeleteAccount($request->user());

$request->validate(['password' => ['required', 'current_password']]);

DB::transaction(fn () => $request->user()->delete());
```

Deleting a member's user row ends each open membership as if they left the workspace: their roles and scopes go, and `MembershipRemoved` is dispatched. Their membership rows are then deleted, and references from ownerships and accepted invitations are set to null. Run the delete in a database transaction: Concierge locks the user row while it ends the memberships, so a membership added at the same moment can't stop the delete halfway.

A soft delete keeps the memberships, so restoring the user brings them back. A starter kit's teams keep their own rows.

# Android session privacy

RemoteControlUrlRules controls the origin label for the connected toolbar.
Display only the scheme, host and non-default port of the validated URL.
Keep the original URL for navigation, reconnection and the service. Never
display its user information, path, query or fragment in the connected toolbar.
Invalid input falls back to the app name.

Saved servers, remote history and WebView state are private to the install.
Disable backups and exclude the private root and credential storage from
both cloud backup and device transfer. Existing connections on the same
phone must survive an update.

Test a direct connection with a port, a relay URL with a path, an IPv6
origin and an invalid URL. Check both sets of Android backup rules in the
release artifact.

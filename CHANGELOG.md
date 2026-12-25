# Changelog

## 1.0.20 — Extracting tar archives: hard links, "." archives, empty folders

Fixed
- **Hard links in a .tar were extracted as empty files, without a warning.** They now get the content of the file they belong to. If you extracted tars that contain hard links with an earlier version, extract them again.
- Archives of a folder's inside (`tar -czf backup.tar.gz .`) can be extracted. Before, they were reported as damaged.
- Empty folders in a .tar are created (first fixed in 1.0.19, which was not released).
- Archives whose names start with `./` show their files in the preview, and the check for enough free disk space works for them.

Changed
- The app reads .tar and .tar.gz itself (old, ustar, GNU and pax formats) instead of using PHP's PharData, which caused all of the above. The `phar` extension is now only needed to make a .tar without JavaScript or on 32-bit PHP.
- Symbolic links in a .tar are left out, and the message counts them. Before, they silently became empty files.
- Damaged or cut-off archives are refused as a whole. Names with `..` and entries that lead through a link are never written.
- bzip2-compressed .tar files need PHP's `bz2` extension, as before.

## 1.0.18 — Tar and Download in steps, with progress

New
- **Tar** and **Download** (several items as one zip) now pack in short steps with a progress bar, Cancel and resume, like Zip since 1.0.17. Big folders no longer end in "504 Gateway Time-out" or at PHP's time limit.
  - Download: the zip is built in the server's temp folder, readable only by the web server's user, and removed once it is sent (or after an hour, when the next archive is started, if nobody fetched it). Only the account that started it can fetch it. Small downloads start at once, without the progress window. Read-only accounts can still download.
  - Tar: paths longer than 100 characters, which made Tar fail before, and files over 8 GB now work.

Good to know
- Extracting a .tar inside the app can leave out an empty subfolder. That comes from PHP's own extractor, as before; the archive does contain the folder, and `tar -xf` restores it.
- Needs 64-bit PHP and JavaScript. Without them, both work in one request as before.

## 1.0.17 — ZIP of big folders in steps, with progress

New
- **Zip** packs in steps of about 3 s and shows a progress bar: percentage, files and size done, the current file and the time left. Before, the whole archive was made in one request, so a big folder ended in "504 Gateway Time-out" (web servers often stop waiting after 60 s) or at PHP's own time limit, and left an unfinished file behind.
  - A step can end in the middle of a file, so one very large file is no problem either. Archives over 4 GB or with more than 65,535 entries work (ZIP64).
  - **Cancel**, or leaving the page, stops the work and removes the unfinished archive. If the connection is lost, the page tries again by itself, then offers **Try again**, and carries on from the last saved step.
  - Items that disappear or can't be read meanwhile are left out, and the message at the end says how many.
  - Files that are already compressed (photos, videos, archives, Office documents) are stored as they are, which is much faster. File permissions are kept in the archive.
  - If more items are ticked than PHP accepts in one form (`max_input_vars`), Zip says so instead of making an archive with items missing.
- The state of a ZIP in progress is kept in `.tfmpp-zip-*.php` next to settings.php (or in the temp folder): owner-only, answers 404 over the web, hidden like the app's other files. Abandoned ones are removed when the next ZIP is started, after an hour.

Good to know
- **Tar** and **Download** (several items as one zip) still work in one request, so the time limits still apply to them. For a big folder, make a ZIP first and download that.
- Needs 64-bit PHP and JavaScript. Without them, Zip works in one request as before.

## 1.0.16 — Properties: folder counts of a selection

Fixed
- Properties for several ticked items that included a folder logged a PHP warning (`Undefined array key "folders"`) in the error log. Each selected folder's line in the breakdown also showed one folder too few, because the folder itself was not counted. The total was right.

## 1.0.15 — Properties and folder sizes

New
- **Properties** (ⓘ in every row's actions, and in the selection bar for the ticked items) opens a dialog with everything about an item:
  - type and MIME type, location, exact size and space on disk;
  - modified, changed and accessed dates;
  - permissions (`0644 -rw-r--r--`), owner and group, inode and hard links, the link target, the web address.
  - Images: width × height and camera details. Text files: lines, encoding, line endings. Zip/tar: entries and unpacked size.
  - Files: MD5 / SHA-1 / SHA-256 checksums, calculated when you click them.
- **Size of a whole folder**: Calculate size adds up everything inside the folder and every folder below it. It shows size and space on disk, file and folder counts, the disk's free space, the biggest items inside (click one to see its own properties), the 10 largest files and a breakdown by file type.
  - Large folders are counted in steps of about 25 s, so no request runs into the web server's time limit. The browser carries on by itself, with live progress, **Stop** and **Continue**. A paused count is kept for an hour and resumes where it stopped.
  - A finished count is remembered for 30 minutes. Reopening shows it at once, and the folder's list fills its Size column from it.
  - Items hidden by the settings and the app's own files are never counted. Links are counted as links, not followed. Files with several hard links count once. `/proc`, `/sys`, `/dev` and `/run` are skipped.
- **Calculate folder sizes** (list footer) fills the Size column for every folder in the open folder. Sorting by Size then works, and the footer total includes the folders.
- Counts in progress are kept in `.tfmpp-walk-*.php` next to settings.php: owner-only, answers 404 over the web, hidden like the app's other files.

## 1.0.14 — Security: names with a slash got past the hidden-item check

Security
- **Critical:** several actions removed `/` from a name (`a/settings.php` → `asettings.php`, or `settings/.php` → `settings.php`) *after* the hidden-items check had looked at the original name. So any signed-in user whose folder contained the app's folder, which is the default on a fresh install, could:
  - download `settings.php` with every password hash (read-only accounts too);
  - overwrite it through the editor's save with PHP code, which then runs with the web server's rights;
  - rename, delete or chmod it, or copy it into a visible folder.

  The same trick reached every hidden item. The check now looks at every form of the name that a handler may use (`fm_name_forms()`). Saving, downloading and copying/moving also check the file itself again.
- Change password: wrong current passwords now count toward the failed sign-in limit, so a session left open can't be used to guess the password.
- Pages send `X-Frame-Options: SAMEORIGIN`, so other sites can't show them in a frame. They also send `Referrer-Policy: same-origin`, so folder paths in the address are no longer passed to the CDNs the pages load from.

Fixes
- Duplicating a file without an extension (`Makefile`) no longer adds a trailing dot to the copy's name.

## 1.0.13 — Sign-in limit, setup code, folders with hidden items

Security
- Sign-in limit: after 5 wrong passwords from one address, that address waits 15 minutes before it can try again. A user name that gets 20 wrong passwords from any number of addresses is locked for everyone for the same time. Locked tries are refused before the password is checked. IPv6 addresses count by their /64 block. Settings › Access › *Failed sign-in limit* sets this to strict (3 tries / 30 min), normal (default), relaxed (10 / 10 min) or off. Counts are kept in `.tfmpp-signin.php` next to settings.php: owner-only, answers 404 over the web, hidden like the app's other files. Deleting that file lifts every lock.
- First-run setup now asks for a one-time setup code. It is written to `.tfmpp-setup-code.php` next to index.php (second line), so only someone with access to the server's files can create the admin account. Before, whoever opened a fresh install first, or opened it after settings.php was deleted, became admin. Wrong codes count toward the sign-in limit. The code file is deleted once the account is created.
- Moving, renaming or deleting a folder is refused when the folder contains the file manager itself, its settings, or an item hidden by a *full path* rule. At a new path those rules no longer match, so the hidden items would have become visible, and a delete would have removed files nobody could see. Items hidden by name stay hidden wherever they go and don't block anything.
- Moving a folder into a folder with the same name (Overwrite = merge) no longer deletes the hidden items it leaves behind. The copy step skips them, and before this fix the cleanup step deleted them.

## 1.0.12 — Security: write checks, hidden items, safe saves

Security
- Upload: the allowed upload types are now checked on the name the file is saved under (`fullpath`), not the browser's file name. Before, a file sent as `a.jpg` with `fullpath=shell.php` got past an images-only list.
- Upload from URL: the name comes from the address's path without its `?query` (`evil.php?a.jpg` no longer counts as a JPG). It can no longer replace a hidden item or one of the app's own files (settings.php).
- Extract (zip/tar): archives are unpacked into a private temporary folder first. Only entries that may be written in that place are moved in: no links, no hidden items, no app files, only allowed upload types. An archive that would not fit on the disk is refused.
- Create, rename, upload and backup now refuse names that are hidden by the settings or that belong to the app (one check, `fm_write_problem()`).
- Zip/tar, Download as zip and folder copies leave out hidden items and the app's own files found *inside* selected folders. Before, zipping or copying a parent folder carried along `.env`-style hidden files and settings.php (password hashes).
- With a root folder of `/`, full-path hiding rules and the app's own files now also apply in folder listings and the walkers (paths like `//var/...` didn't match).
- For users who aren't administrators, the app's own index.php is off limits (not listed, opened, edited or replaced): its code runs with the file manager's rights.
- Sign-in: an unknown user name now takes as long to answer as a wrong password. A non-string token or user name no longer causes a 500.

Fixes
- Forms whose text contained both "ajax" and "save" (a rename to `ajax-save.js`, a backup of `save.txt`) were read as an empty JSON request and silently did nothing. The body is now read as JSON only when its Content-Type is application/json (the editor's save).
- Upload: each piece is checked for a complete write (a full disk was reported as success with a truncated file). A failed final rename is reported. A refused upload no longer creates its folders. The leftover `.part` is removed.
- Editor backup: saved as `.name.YYYYmmdd-HHMMSS.bak` (a dot file) instead of `name-date.bak`, which websites serving the folder handed out as plain text. It notes when the folder is served by a website.
- Creating a folder no longer calls mkdir twice.

Also in this release (1.0.11 was never published)
- **Editor save is atomic:** the content is written to a temporary file next to the original, checked, given its mode
  and owner, and renamed into place. A full disk no longer leaves a half-written file. A file that disappeared while
  open answers with an error instead of a page the editor took for "saved".
- **IP rules** use the connection address. X-Forwarded-For is read only from the new *Trusted proxies* list
  (addresses/CIDR), right to left. CF-Connecting-IP / Client-IP are never trusted.
- **Sign out** needs the account menu's form (POST + token), so a link on another site can't sign you out.
- **Archives:** two archives made in the same second get `-2` instead of replacing each other. They are built under a
  hidden name and checked (ZIP `close()`, TAR completeness) before they appear. TAR keeps empty folders.

## 1.0.10 — Move keeps every file type

- **Move no longer refuses files by type.** With *Allowed types when creating or renaming* set (e.g. `php`), moving
  files failed with "this file type is not allowed" for every other type (`.md`, `.jar`, `LICENSE`, `.gitignore`…),
  while folders and Copy went through. A move keeps the file's name, so it creates no new type; the setting still
  applies where a name is chosen (new file, rename).

## 1.0.9 — update dialog confirms the result

- When the answer to **Update now** or **Roll back** can't be read (for example a notice printed by the version
  that ran the update, as 1.0.7 did on PHP 8.5, or a timeout), the dialog asks the server which version is now
  running. If it is the new one it says "Updated to version …" and reloads; otherwise it shows what the server
  answered, instead of "The server did not answer (200)".

## 1.0.8 — PHP 8.5, private-file check

- **PHP 8.5:** `curl_close()` (a no-op since PHP 8.0, deprecated in 8.5) is no longer called. With PHP errors shown,
  its notice was printed into the update check's answer and broke it ("The check did not finish").
- **Notices can't break the app any more:** deprecation notices are written to the Error log and never printed, and
  ajax/JSON answers never contain printed warnings. If an answer still can't be read, the update dialog shows what
  the server sent.
- **Setup check › Private files:** requests settings.php and the error log through the web server as a visitor would.
  If either comes back as source (a web server that hands out .php files as text), the row turns red with the fix
  for this server (nginx lines with its PHP-FPM socket, or Apache), and suggests keeping settings.php outside the
  web folder (TFMPP_SETTINGS).
- **Setup check › PHP errors in pages:** a note when PHP prints its errors into pages.
- Tested on PHP 8.5.12.

## 1.0.7 — Setup check tests the connection to GitHub

- **Setup check › Internet › Connection to GitHub.** Tests what updates need, step by step: name lookup, a
  connection to port 443, then the HTTPS answer over the updater's own route (curl, PHP sockets or the https
  wrapper). The first step that fails is named with its likely cause and commands for this server: e.g. PHP can't
  reach systemd-resolved because its PHP-FPM service is sandboxed (PrivateNetwork, IPAddressDeny…) or chrooted,
  only one name is filtered, outgoing connections are blocked, or HTTPS fails (proxy, clock, CA certificates).
- Runs when Setup check or Environment opens (result kept for 10 minutes; **Check again** tests anew). With update
  checks switched off it never contacts GitHub by itself and offers **Test now** instead.

## 1.0.6 — updates without curl

- **Check for updates and Update now work without the PHP curl extension.** When curl is missing or switched off,
  the updater talks to GitHub over PHP's own stream sockets (TLS with full certificate checks), or PHP's https
  wrapper when sockets are disabled and `allow_url_fopen` is on. The same rules apply on every route: GitHub hosts
  only, every redirect checked, size limit, SHA-256 and version check, self-test with automatic roll back.
  Upload from URL still needs curl (its address pinning depends on it).
- Setup check: curl that is installed but has `curl_init` / `curl_exec` in `disable_functions` now shows as
  "functions disabled", and its description says what still works.

## 1.0.5 — settings export / import, clearer copy/move results

- **Settings › Export / Import.** Export downloads every setting and user (with password hashes) as a .json file.
  Import shows what would change before anything happens, then asks for your password. Every value is checked like
  on the Settings page; values that don't fit the server keep their current value, a user whose own folder doesn't
  exist is skipped (never turned into an administrator), sign-in can't be switched off and address rules that would
  block you are refused. The current settings are saved first (the last three backups are kept, owner-only, hidden).
- **Copy / move keeps the app's own files.** Copying a backup of the app over the running one no longer reports
  "protected" errors: settings.php, the error log and caches of the running file manager are kept (also when they
  don't exist yet, so a copied settings.php can't bypass Import's checks), the dialog says so before you start, and
  the result is a note, not an error.
- Items hidden by the settings are reported as "kept" in the same way.
- **Security: links can't lead out of a user's folder.** For everyone but administrators, the root folder is now a
  hard boundary: a symbolic link that points outside it (or a path through one) can't be browsed, opened, downloaded,
  edited, written to, copied, moved, uploaded into or searched, and archives leave such links out. The file list shows
  "outside your folder" instead of the link's target. (Users could not create such links themselves; this closes it for
  links placed by someone with shell access, as in the original Tiny File Manager.)

## 1.0.4 — copy/move conflicts, updates, setup check, error log

### Copy and move
- Copy/move no longer fails silently when names already exist in the destination. New choice under
  Copy/Move: Skip (default), Overwrite (files replaced, folders merged) or Keep both ("name (1).ext"),
  for all items or per item. The dialog checks the destination first and marks the clashing items;
  the result message names every item that was skipped, renamed or refused, and why.
- Fixed: Copy silently overwrote an older file of the same name; Move reported success for skipped items.
- Security: copying never writes through a symbolic link in the destination (a link to a file is replaced
  as a link; a linked folder is never merged into).

### Updates
- Account menu shows the version and "Check for updates" (administrators). A daily background check
  (Settings > Advanced) puts a dot on the avatar when a newer release exists; the update dialog shows the
  release notes. Update now downloads the release from GitHub Releases, checks its SHA-256, version and
  PHP syntax, keeps the running version as a backup, replaces the file and self-tests it, rolling back
  automatically on failure. Roll back is offered afterwards.

### Setup check (new)
- Account menu > Setup check (also a tab in Environment): what the server needs for every feature
  (PHP extensions, upload limits, writable folders, HTTPS, shell_exec, Environment tools, sign-in) and the
  exact command to fix each missing part, for Debian/Ubuntu, RHEL-family and Alpine. Commands are shown
  and copied, never run. Includes a one-click test that an upload piece gets through the web server and PHP.

### Error log (new)
- Account menu > Error log (administrators): PHP warnings, uncaught exceptions and fatal errors, failed
  actions, settings problems and sign-in failures, grouped, searchable, downloadable, with "Copy as bug
  report". A red dot shows new errors. Stored next to settings.php in a file the web server can't serve,
  owner-only, rotated at 1 MB; never records passwords or tokens; sign-in failures limited per address.

### Environment
- Works when PHP has shell_exec disabled: versions from the package database, disks / processes / ports /
  interfaces / system details from /proc and /sys, SSH settings from sshd_config, updates from
  update-notifier. A "Limited view" notice explains the rest; health badges show "—" instead of a fake 0.
- Lists PHP-FPM pools started by their own service and reads combined php-fpm.conf files per section.
- Fixed: IPv4 loopback written as IPv6 (::ffff:127.0.0.1) was counted as a public port.

### Portability
- Fixed: the app failed to parse at all with short_open_tag=On (PHP's default without a php.ini).
- Fixed: hosts that disable functions such as set_time_limit, ini_set, chmod, symlink, curl_exec or
  readfile crashed on every page under PHP 8; the app now degrades feature by feature.
- settings.php and the error log are created owner-only even where chmod is disabled.

### Interface
- Link-styled buttons kept the link colour once visited (text invisible on primary buttons).

## 1.0.3 — security fix

- **Upload from URL (international names).** curl converts an international domain name to its `xn--` form, so the
  address pin set for the original spelling did not apply and curl looked the name up again. Names are now converted
  to the ASCII form before the check (or refused without the intl extension), only valid host names are accepted, and
  every connection is forced to the checked address with `CURLOPT_CONNECT_TO` before anything is sent. Proxies from
  the environment are no longer used.

## 1.0.2 — security fix

- **Upload from URL (SSRF, parser differences).** Addresses with a user name, backslashes, spaces, control characters
  or an encoded host are refused, a trailing dot is ignored, and curl now receives an address rebuilt from the checked
  parts, so PHP and curl always agree on the host. After each request the connected IP must equal the checked one,
  otherwise the download is discarded.
- **Upload from URL (IPv6 forms).** Addresses are checked in binary form: IPv6 only within global unicast
  (2000::/3), excluding 6to4, Teredo and documentation ranges, which also rules out NAT64 (64:ff9b::/96),
  IPv4-compatible, unique-local and link-local addresses; IPv4-mapped addresses are checked as IPv4. IPv4 additionally
  excludes CGNAT, link-local, benchmarking, multicast and reserved ranges.

## 1.0.1 — security fixes

- **Settings are for admins only.** Full-access users with an own folder can no longer open Settings, the server
  browser, image previews or server tools. Before, they could change the root folder, other users' passwords or
  switch on server tools, and so escape their folder. An admin is a full-access user without an own folder; at
  least one must remain, and you can't give your own account a folder.
- **Upload from URL (SSRF).** Redirects are now followed by the app and every hop is checked (http/https only,
  blocked ports, all A and AAAA addresses must be public, including IPv4-mapped IPv6, CGNAT and link-local), and each
  request is pinned to the checked address, which also stops DNS rebinding. Without the curl extension the feature
  is refused instead of following unchecked redirects.
- **Hidden items.** A request could skip the hidden-items check by adding `type=settings_all` (with or without
  `ajax`); the check is now only skipped for an admin's Settings request with a valid token, which always finishes
  before any file action or page can run.

## 1.0.0 — Tiny File Manager++ (fork of Tiny File Manager 2.6)

### Added
- New interface: light and dark theme, coloured icons, compact one-screen layout, styled dialogs.
- Download of several selected files and folders as one zip, with a progress spinner; leftover temporary zips are cleaned up.
- Settings page for every option, with side tabs, defaults, reset, search, and a Users tab.
- Pickers and editors instead of typed values: server folder/image browser, IP list editor (IPv4/IPv6 checks, "add my address"), file-type editor with quick-add groups, hidden-items editor, editor-language editor, date format presets.
- First-run setup screen that creates the admin account.
- Change password page with strength meter and password generator; other sessions are signed out after a change.
- Optional server tools (off by default): Environment page, scheduled jobs (cron and systemd timers, with disable/enable/delete) and a log viewer.
- `TFMPP_SETTINGS` environment variable for the location of `settings.php`.
- Built-in default images, so the PHP file alone is a complete install.

### Changed
- Settings and users are stored in `settings.php`; the PHP file is never rewritten. A `config.php` is migrated once.
- Hidden items accept wildcards and full paths in any case, and are enforced for every action, search and direct links, including everything inside hidden folders.
- Allowed file types and editor languages match case-insensitively and accept wildcards.
- Safer defaults: no built-in password, PHP errors hidden, root folder = document root.
- Docker image based on PHP 8.3; Docker Compose keeps users and settings in a volume.
- Requires PHP 7.2 or newer.

### Fixed
- Rename / create refused upper-case extensions of allowed types (`Notes.TXT`).
- Search showed hidden files.
- The app's own `settings.php` (password hashes) could be viewed or downloaded by any signed-in user.
- The editor requested non-existent colouring modes for `.txt`, `.log` and similar files.
- Uploads from other clients than the upload page caused PHP warnings.
- With no users configured, sign-in was silently switched off.

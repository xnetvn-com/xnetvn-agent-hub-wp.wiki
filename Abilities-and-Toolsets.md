# Abilities and Toolsets

xNetVN Agent Hub WP exposes a closed catalogue of reviewed WordPress operations as MCP tools. Each ability is registered privately through the WordPress Abilities API: it has a fixed English description, a strict input and output schema, a risk tier, a toolset, a visibility capability and annotations. The plugin's own definition map is authoritative; the catalogue is not a pass-through to every ability on the site (`src/Abilities/Registry.php`, `docs/en/specs/M1-core.md`).

The release contains **62 abilities in six toolsets**. That total is verifiable from the pack definitions: 19 content tools (`src/Abilities/Packs/Content/ContentPack.php`), 9 taxonomy tools (`src/Abilities/Packs/Taxonomy/TaxonomyPack.php`), 7 media tools (`src/Abilities/Packs/Media/MediaPack.php`), 10 comment tools (`src/Abilities/Packs/Comments/CommentsPack.php`), 12 user tools (`src/Abilities/Packs/Users/UsersPack.php`) and 5 system tools (`src/Abilities/Packs/System/SystemPack.php`). A `blocks` toolset appears in milestone planning but is not registered in this release (`docs/en/specs/M2-content.md`).

## The tier model

Risk tiers are ordered: `read` < `write` < `destructive` < `admin` (`src/Domain/RiskTier.php`). A key requests a maximum tier; the site has a separate ceiling. Both must admit the ability before any WordPress capability is checked.

| Tier | What it permits | Typical examples | Issuance guard |
|---|---|---|---|
| `read` | Reads site data without changing it | `list-posts`, `get-media`, `get-session-info` | `use_xnetvn_agent_hub_wp` |
| `write` | Creates or changes content, usually reversibly | `create-post`, `update-term`, `moderate-comment` | `edit_posts` |
| `destructive` | Permanently removes data or purges it | `delete-post`, `delete-media`, `purge-comments` | `delete_posts` |
| `admin` | Site-wide user and role administration | `create-user`, `set-user-role`, `terminate-user-sessions` | `manage_xnetvn_agent_hub_wp` |

The site ceiling defaults to `destructive`, and the `admin` tier is disabled by default (`src/Persistence/WpSiteSettings.php`). Creating a key above `write`, or rotating one, requires the owner's current password (`src/Auth/KeyService.php`). A high tier never replaces a core permission: an object-level check still runs inside the WordPress REST controller or the reviewed direct API call.

## Toolsets

| Toolset | Abilities | Visibility gate | Representative abilities |
|---|---:|---|---|
| `system` | 5 | `read` | `get-session-info`, `discover-abilities`, `execute-ability` |
| `content` | 19 | `edit_posts` | `list-posts`, `create-post`, `delete-post` |
| `taxonomy` | 9 | `read` | `list-terms`, `assign-post-terms`, `delete-term` |
| `media` | 7 | `upload_files` | `list-media`, `upload-media-from-data`, `delete-media` |
| `comments` | 10 | `moderate_comments` | `list-comments`, `moderate-comment`, `purge-comments` |
| `users` | 12 | `list_users`; profile tools use `read` | `list-users`, `update-my-profile`, `set-user-role` |

`system` is always enabled and is appended to every key scope (`src/Domain/Scope.php`). It provides session and site identity, bounded discovery of the abilities the caller may use, schema lookup, and a policy-bound `execute-ability` meta-tool. The meta-tool rechecks the target's full policy, refuses recursion and cannot reach a name outside the private registry (`src/Abilities/Packs/System/SystemPack.php`).

`content` covers posts, post types and statuses, revisions, featured media, sticky posts, registered post meta and search. `taxonomy` covers registered REST-enabled taxonomies, terms and post-term assignment, including bounded bulk operations. `media` covers attachment listing and updates, inline and remote upload, upload limits and permanent deletion. `comments` covers listing, counts, creation, replies, editing, moderation, bulk moderation and purge. `users` covers listing, roles, capabilities, the caller's own profile, user creation and update, role and status changes, password-reset mail and session termination.

The visibility gate only decides whether an ability may appear in a listing. It never authorizes the operation; object-level WordPress permissions remain authoritative (`docs/en/specs/M2-taxonomy.md`, `docs/en/specs/M5-users.md`).

## Per-key scope

A key carries an immutable `Scope` with six restrictions (`src/Domain/Scope.php`):

- **Maximum tier** — the highest risk the key may use.
- **Enabled toolsets** — `system` plus any opt-in packs.
- **Ability allowlist** — when present, only these abilities are reachable.
- **Ability denylist** — always refused.
- **IP allowlist** — CIDR networks from which the key may authenticate; empty means unrestricted.
- **Expiry** — an absolute UTC timestamp; destructive and admin keys cannot be non-expiring.

Updates to a key can only narrow this scope. The service rejects a tier increase, an added toolset, a removed deny entry, a widened allowlist, a later expiry or a broader IP range (`Scope::is_narrower_than()` in `src/Domain/Scope.php`, `KeyService::patch()` in `src/Auth/KeyService.php`). A key is therefore a ceiling on the owner's authority, never an independent grant (ADR-0005).

## What capability intersection means for one request

Every term below must succeed. There is no "any of" path and no term that adds authority (`src/Policy/Policy.php`):

1. The transport is `http` or `stdio`; HTTP must carry a verified `AuthContext`.
2. The site setting enables MCP and the policy is readable.
3. The ability's tier is at or below the **site ceiling**.
4. If the tier is `admin`, the site explicitly allows the admin tier.
5. The tier is at or below the **key's maximum tier**.
6. The ability's toolset is enabled on the key.
7. The ability is not denied, and satisfies the allowlist when one exists.
8. A third-party ability has been explicitly approved by name.
9. The key owner currently holds the ability's **visibility capability**.
10. Optional policy filters do not deny the request; a malformed or erroring filter denies.

Only then does the ability run, and the underlying WordPress permission callback still applies. The owner's capabilities are resolved live for that request, so a role change, ban or deleted account takes effect on the next call (`src/Auth/Authenticator.php`, ADR-0005).

## How an administrator decides what to expose

Start from the least authority that completes the job:

1. Keep the site ceiling at `read` or `write` unless destructive work is genuinely required; leave the admin tier off.
2. Enable only the toolsets the client needs. System is automatic and low risk.
3. Give each key the lowest tier and the shortest practical expiry.
4. Deny individual dangerous abilities on keys that otherwise need a broad toolset.
5. Restrict key use to named roles when only some roles should delegate.
6. Add a site or key IP allowlist when clients run from known networks.
7. Approve third-party abilities by exact name only after review; unknown annotations are treated as destructive.
8. Consider disabling the adapter's own default server so this endpoint is the only MCP surface (`docs/user-guide.md`, `src/Mcp/ServerGateway.php`).

The **Agent Hub > Tools** screen lists the reviewed catalogue with tier and toolset, and the management status endpoint reports the registered ability count (`src/Rest/SettingsController.php`). They show the catalogue and status; neither grants access.

## Permanent exclusions

No tool executes PHP, SQL or shell commands, edits plugin or theme files, writes `wp-config.php` or `.htaccess`, reads secrets or password hashes, manages API keys, installs arbitrary ZIPs, or disables the plugin's own protections (`src/Policy/HardDeny.php`, `docs/en/architecture/overview.md`). Media persistence is allowed only through reviewed core upload APIs into the site's uploads directory. These exclusions cannot be enabled by a setting, a key scope or an extension.

See [[Security-Model]] for the controls around each request and [[Key-Management]] for issuing and narrowing a key.

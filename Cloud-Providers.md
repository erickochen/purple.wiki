purple keeps `~/.ssh/config` in sync with 18 cloud providers: spin up a VM and it appears in your host list, destroy it and the entry dims so your list never lies. No more manual config edits after a Terraform run. Multiple accounts per provider run side by side. Each provider is configured with an API token (or credentials file). Synced hosts get an alias prefix (a short provider identifier followed by the server name, e.g. `do-web-1` for a DigitalOcean droplet named "web-1") and are tracked via comments in your config. Provider configs with multi-alias Host lines are fully supported: deleting one alias from the TUI keeps the surviving aliases and their shared directives in place.

## Supported providers

| Provider | Auth | CLI setup |
|----------|------|-----------|
| **AWS EC2** | `~/.aws/config` and `~/.aws/credentials` profile (assume-role chains included), access key pair, STS session credentials or the `AWS_*` environment variables | `purple provider add aws --profile default --regions us-east-1,eu-west-1` |
| **Azure** | Service principal JSON or Bearer token | `purple provider add azure --token /path/to/sp.json --regions SUBSCRIPTION_ID` |
| **DigitalOcean** | Personal access token | `purple provider add digitalocean --token YOUR_TOKEN` |
| **GCP** | Service account JSON or access token | `purple provider add gcp --token /path/to/sa-key.json --project my-project` |
| **Hetzner** | API token | `purple provider add hetzner --token YOUR_TOKEN` |
| **i3D.net** | API key | `purple provider add i3d --token YOUR_API_KEY` |
| **Leaseweb** | API key | `purple provider add leaseweb --token YOUR_API_KEY` |
| **Linode (Akamai)** | API token | `purple provider add linode --token YOUR_TOKEN` |
| **NetBox** | API token + instance URL (v2 `nbt_` and classic tokens) | `purple provider add netbox --url https://netbox.example.com --token YOUR_TOKEN` |
| **Oracle Cloud (OCI)** | `~/.oci/config` file, `[DEFAULT]` or a named profile | `purple provider add oracle --token ~/.oci/config --compartment OCID` |
| **OVHcloud** | App key + app secret + consumer key | `purple provider add ovh --token APP_KEY:APP_SECRET:CONSUMER_KEY --project PROJECT_ID` |
| **Proxmox VE** | API token + cluster URL | `purple provider add proxmox --url https://pve:8006 --token TOKEN` |
| **Scaleway** | Secret key | `purple provider add scaleway --token YOUR_TOKEN --regions fr-par-1` |
| **Tailscale** | Local CLI (no token) or API key | `purple provider add tailscale` |
| **Teleport** | Local `tsh` CLI (no token, `tsh login` first) | `purple provider add teleport --user root` |
| **TransIP** | RSA private key or Bearer token | `purple provider add transip --token LOGIN:~/.transip/key.pem` |
| **UpCloud** | API token | `purple provider add upcloud --token YOUR_TOKEN` |
| **Vultr** | API token | `purple provider add vultr --token YOUR_TOKEN` |

## Setting up a provider

Press `S` in the TUI to open the provider list. Navigate to a provider and press `Enter` to open the configuration form. The form starts with required fields only (e.g. just Token for DigitalOcean, or Token + Profile + Regions for AWS). Press `Tab` or `Down` from the last required field to expand and see optional fields like alias prefix, default user and SSH key. Fill in your credentials and confirm to start syncing. The provider list shows sync status, last sync time and stale host counts.

Provider list keybindings:

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate |
| `Enter` | Configure provider |
| `s` | Sync selected provider |
| `d` | Remove provider |
| `X` | Purge stale hosts for selected provider |
| `PgDn` / `PgUp` | Page down / up |
| `q` / `Esc` | Back (cancels running syncs) |

## How sync works

When you sync a provider, purple calls the provider's API to get a list of servers, then diffs them against what is already in your SSH config:

1. **Existing hosts** are identified by their `# purple:provider name:server_id` comment (or `name:label:server_id` for [multi-account configs](#multiple-accounts-per-provider)). This is how purple tracks which config entries belong to which provider/config
2. **New servers** get an alias built from the provider prefix and a sanitized server name (e.g. `do-web-1` for a DigitalOcean droplet called "web-1"). Non-alphanumeric characters become hyphens. If the alias collides with an existing host, a numeric suffix is appended
3. **Changed servers** (IP or metadata) are updated in place. Only the changed directives are rewritten. Unchanged directives preserve their original formatting
4. **Provider config changes** (the default username or SSH key) propagate to every existing host from that provider on the next sync, so you change it once instead of editing each host. A host where you set a different username or key by hand keeps your value: purple only updates hosts still on the provider default
5. **Status changes** (running/stopped) are treated as volatile. A status change alone does not trigger a config rewrite. The value is stored and displayed when the host is updated for other reasons
6. **Disappeared servers** are marked stale (see below) rather than removed, unless `--remove` is passed

## Multiple accounts per provider

Run two AWS accounts (work + personal), three DigitalOcean teams or any mix in the same purple. Each account is a separate config under the same provider, with its own credentials, its own alias prefix and its own host set in `~/.ssh/config`.

To add a second config of an existing provider:

1. Open the provider list (`S` from host list).
2. Highlight the provider that already has one config and press `a` (`add config`).
3. Give the existing config a label (e.g. `default`) and the new config a label (e.g. `work`).
4. Fill in the new config's credentials.

Purple atomically rewrites:
- `~/.purple/providers` from `[digitalocean]` to `[digitalocean:default]` + `[digitalocean:work]`
- existing host markers in `~/.ssh/config` from `# purple:provider digitalocean:N` (legacy 2-segment) to `# purple:provider digitalocean:default:N` (3-segment) so they stay owned by the relabeled config

To add a third (or fourth, fifth, ...) config, press `a` on the same provider row again. The form now starts with a `Name` field at the top; type a unique label (lowercase letters, digits, hyphens, up to 32 characters) and fill the credentials. Empty or already-used names are rejected up front so the save never fails partway. The same form opens if you delete one labeled config and want to add it back: type the name you want and the section lands in the file with the other configs untouched.

Once you have multiple labeled configs, the provider list shows a tree: the provider name with `(N configs)`, expand with Enter or Space to see and pick a specific config. `s` on a labeled leaf syncs only that config; `s` on the provider header syncs all of them in sequence. `d` on a leaf removes only that one config; the provider's group header in `~/.ssh/config` stays as long as another labeled config still has hosts there.

Each labeled config gets its own `vault_role` and `vault_addr`, so work and personal can sign short-lived SSH certs against their own Vault servers and roles.

CLI:

```bash
purple sync digitalocean              # sync ALL DO configs
purple sync digitalocean:work         # sync the work config only
purple provider add digitalocean --label work --token dop_v1_xxx
purple provider remove digitalocean:work     # one config
purple provider remove digitalocean           # ALL DO configs
```

Label rules: lowercase letters, digits and dashes only; max 32 chars; no leading or trailing dash. Empty labels and uppercase are rejected.

Provider tags from the API response are stored in `# purple:provider_tags` and always exactly mirror the remote. User tags in `# purple:tags` are never modified by sync.

Provider credentials are stored in `~/.purple/providers` (INI format, same atomic write pattern as the SSH config).

## Vault SSH certificate signing per provider

Every provider config accepts two optional fields for the HashiCorp Vault SSH secrets engine: `vault_role` (e.g. `ssh-client-signer/sign/engineer`) and `vault_addr` (e.g. `https://vault.example.com:8200`). When set, all hosts synced from that provider inherit both values and purple will sign short-lived SSH certificates on connect. Individual hosts can override the inherited role via `# purple:vault-ssh` and the inherited address via `# purple:vault-addr` independently, so a host can keep the provider's role while pointing at a different Vault server or vice versa. With `vault_addr` configured you no longer need to export `VAULT_ADDR` in your shell. See [[Vault SSH Certificates]] for setup, prerequisites, the `V` bulk-sign key and troubleshooting.

## Syncing

In the TUI, press `s` on a provider in the provider list to sync it. Syncs run in background threads with cancel support (press `q`/`Esc` to cancel running syncs). Auto-sync runs on startup for providers that have it enabled.

The CLI alternative for scripting:

```bash
purple sync                     # sync all providers
purple sync digitalocean        # sync single provider
purple sync --dry-run           # preview changes without writing
purple sync --remove            # remove hosts deleted from provider
```

## Auto-sync

Auto-sync runs on startup for providers that have it enabled. Default is on for all providers except Proxmox and NetBox (both self-hosted; self-signed TLS and VPN-only networks make unattended sync less reliable). You can toggle auto-sync per provider in the TUI provider form or via the CLI:

```bash
purple provider add digitalocean --token TOKEN --no-auto-sync   # disable
purple provider add digitalocean --token TOKEN --auto-sync      # re-enable
```

## Provider metadata

Provider metadata (server details like region, instance type and OS) is stored as `# purple:meta key=value,key=value` comments in your SSH config. The detail panel (press `v` to toggle) displays these under the provider name heading. Metadata keys match provider terminology (e.g. AWS uses "instance" for instance type, GCP uses "machine" for machine type). Each provider pushes different metadata fields:

| Provider | Metadata fields |
|----------|----------------|
| AWS EC2 | region, instance, os, status, via (only on a host routed through Session Manager) |
| Azure | region, vm_size, image, status |
| DigitalOcean | region, size, image, status |
| GCP | zone, machine, os, status |
| Hetzner | location, type, image, status |
| i3D.net (dedicated) | type, specs |
| i3D.net (FlexMetal) | location, type, os, status |
| Leaseweb (dedicated) | location, specs, status |
| Leaseweb (cloud) | region, type, image, status |
| Linode | region, plan, image, status |
| NetBox (device) | location, role, os, type, status |
| NetBox (VM) | location, role, os, cluster, status |
| OCI | region, shape, os, status |
| OVHcloud | region, type, image, status |
| Proxmox VE | node, type, specs, os, status |
| Scaleway | zone, type, image, status |
| Tailscale | os, status |
| Teleport | cluster, address, type |
| TransIP | zone, plan, os, status |
| UpCloud | zone, plan, image, status |
| Vultr | region, plan, os, status |

## Provider tags

Cloud provider tags and labels are synced into `# purple:provider_tags` comments. These are always replaced on sync to match the remote exactly. Your own tags in `# purple:tags` are never touched by sync.

## Stale hosts

When a provider no longer returns a host (e.g. a VM was deleted), the host is marked stale instead of being silently kept or hard-deleted.

- Stale hosts appear **dimmed** in the host list and sort to the bottom
- Press `X` to purge stale hosts (shows host names before deletion)
- Per-provider purge from the provider list
- Stale hosts automatically clear when they reappear in the next sync
- Partial sync failures suppress stale marking to prevent false positives
- Editing a stale host clears the stale marker on save
- Filter with `tag:stale` (substring) or `tag=stale` (exact)

## Managing providers

In the TUI provider list: `d` to remove a provider, `X` to purge stale hosts for the selected provider. The provider list is sorted by last sync time.

CLI alternative:

```bash
purple provider list                # list configured providers
purple provider remove digitalocean # remove provider
```

---

## Provider-specific details

### AWS EC2

Multi-region sync. AMI names (Amazon Machine Image, the template used to create the instance) resolved for OS metadata. Tags synced (excluding internal `aws:*` tags). SigV4 request signing (AWS's authentication protocol that signs every HTTP request with your credentials).

**Authentication options:**
- `--profile default` reads `~/.aws/config` and `~/.aws/credentials`
- `--token AKID:SECRET` for inline credentials
- `--token AKID:SECRET:SESSION_TOKEN` when the credentials are temporary
- Neither flag, in which case purple reads `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from the environment, plus `AWS_SESSION_TOKEN` when the session needs one

Order of precedence: a profile wins over an inline token, which wins over the environment. The environment is read whenever the profile is empty and the token does not resolve to a key pair, so `purple provider add aws --regions eu-central-1` is a complete setup when your shell already exports credentials. A set profile is used on its own rather than as a first attempt, so a profile that is missing fails the sync instead of falling through to the token or the environment. Clear it with `--profile ""` to get the fallthrough back.

**Both AWS files are read.** `~/.aws/config` and `~/.aws/credentials` are merged per profile name, with the credentials file winning key by key. Named profiles are `[profile name]` in the config file and `[name]` in the credentials file; `default` is bare in both. `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE` move either file. Blanking one of those variables means no file rather than the default one.

The key pair is the exception to the key-by-key merge: `aws_access_key_id`, `aws_secret_access_key` and `aws_session_token` come from one file together. Signing an id from one file with a secret from another only ever gets you `SignatureDoesNotMatch`, so purple names the half that is missing instead.

In the TUI the Profile field is a picker. Press `Space` on it and purple lists the profiles it found, marking the ones that assume a role and the ones it will refuse, with the reason. Picking one also fills in that profile's region when Regions is still empty.

**Several accounts under one Organization.** This is the usual AWS shape: one key pair, a role per account. Put the role in `~/.aws/config`:

```ini
[profile org-prod]
role_arn = arn:aws:iam::111122223333:role/Admin
source_profile = base
region = eu-west-1

[profile org-dev]
role_arn = arn:aws:iam::444455556666:role/Admin
source_profile = base
region = eu-west-1
```

with the keys in `~/.aws/credentials`:

```ini
[base]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

Then give each account its own purple config:

```bash
purple provider add aws --label prod --profile org-prod --regions eu-west-1
purple provider add aws --label dev --profile org-dev --regions eu-west-1
```

purple walks to the profile that holds the keys and calls `sts:AssumeRole` once per hop, so a `source_profile` that itself assumes a role works too. A profile it reaches through `source_profile` stops at its own keys, the way the AWS CLI does, so a `role_arn` sitting beside those keys is not a further hop. A profile may name itself as its own `source_profile`, which is how you keep static keys and a role in one block; a chain that points back at itself any other way is refused by name. When the credentials doing the assuming are themselves an assumed-role session, the requested duration is capped at one hour, which is what AWS requires.

**What purple does not do for you:** `credential_process`, `credential_source`, `mfa_serial`, `web_identity_token_file` and IAM Identity Center (`sso_session` / `sso_start_url`) profiles are each reported by name rather than guessed at. A sync runs in the background with no terminal, so it cannot run your command, read an instance role, exchange an OIDC token or ask for an MFA code. For any of them, `aws configure export-credentials --profile <name>` gives you a key pair you can paste or export.

Where two sources could both answer, purple follows the AWS CLI's own order. A key pair in `~/.aws/credentials` beats `credential_process`; one in `~/.aws/config` loses to it. Identity Center beats a leftover key pair either way.

An Identity Center profile is reported even when `~/.aws/credentials` still holds the key pair it had before the migration. `aws configure sso` leaves that block in place. The AWS CLI runs its SSO provider first, so those keys usually reach a different account than `aws --profile x` does. Reporting the profile beats syncing the wrong account's instances.

**Session Manager as a transport:** set `--ssm auto` (Session Manager in the TUI form) and purple asks AWS Systems Manager which managed nodes are online, then writes the proxy command AWS documents for each one:

```
Host aws-worker-eu
  HostName i-0a1b2c3d4e5f60003
  ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p' --profile org-prod --region eu-west-1"
```

The instance ID becomes the `HostName`, which is what `%h` hands to `--target`. `ssh`, `scp`, `sftp` and the file browser all work unchanged, through a tunnel the instance opens outbound, so no inbound port has to be open and no bastion is needed. An instance with no public or private address at all shows up for the first time, because Session Manager does not need one.

Instances Systems Manager does not report keep their IP address, so nothing that already worked changes. Three modes:

| Mode | What it does |
|------|--------------|
| `off` | Default. Hosts connect to their IP address. |
| `auto` | Ask Systems Manager per region and route only the nodes it reports online. |
| `always` | Route every instance without asking. For a caller allowed `ssm:StartSession` but not `ssm:DescribeInstanceInformation`. |

Needs the AWS CLI and the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) on your PATH, an instance running SSM Agent with the `AmazonSSMManagedInstanceCore` policy plus `ssm:StartSession` on both the instance and the `AWS-StartSSHSession` document. SSH keys still apply: Session Manager is the transport, not the authentication. Setting the mode back to `off` removes the command purple wrote on every host that has an address to fall back to and leaves a `ProxyCommand` you wrote by hand alone. An instance with no address at all keeps its command, because withdrawing it would leave nothing that reaches the host.

The proxy command carries the region and, when one is set, a `--profile`. It passes no credentials of its own, so purple's own token field never reaches the session. With Session Manager on and no profile set, the `aws` CLI falls back to its own credentials and purple says so when you save. A profile name purple cannot quote into that line, one holding a space or a quote, is refused when you save rather than on the next sync.

**Environment variables are captured once, at startup.** A TUI you left open keeps the values it launched with, so refreshed STS credentials only land after a restart. Running `purple sync` from your shell starts a new process and picks up whatever is exported right then.

**Temporary credentials:** access keys that start with `ASIA` come from AWS STS, which is what IAM Identity Center (SSO), `assume-role` and `get-session-token` hand out. They only work when the session token travels with them, so purple reads it from `aws_session_token` in the profile or from a third part on the inline token, then signs it into the request as `x-amz-security-token`. Note that these sessions are short, often an hour, so a profile keeps working where a pasted inline token goes stale.

**Region selection:** TUI shows a region picker with geographic grouping. CLI uses `--regions us-east-1,eu-west-1`.

### Azure

Multi-subscription sync via the Azure Resource Manager API. Batch IP resolution (3 list calls per subscription: VMs, NICs, Public IPs).

**Authentication:**
- Service principal JSON file. Supports both az CLI format (`appId`/`password`/`tenant`) and portal format (`clientId`/`clientSecret`/`tenantId`)
- Raw Bearer token (e.g. from `az account get-access-token`)

**Subscriptions:** passed via `--regions SUBSCRIPTION_ID_1,SUBSCRIPTION_ID_2`.

VM tags are synced as host tags.

### DigitalOcean

Personal access token. Page pagination.

```bash
purple provider add digitalocean --token YOUR_TOKEN
```

### GCP (Compute Engine)

Multi-zone sync via the aggregatedList API (a single GCP API call that returns instances from all zones at once). Empty zone filter syncs all zones.

**Authentication:**
- Service account JSON key file (purple creates a JWT (JSON Web Token) signed with RS256 (RSA + SHA-256) and exchanges it for an OAuth2 access token. Scope: compute.readonly)
- Raw access token (e.g. from `gcloud auth print-access-token`)

Requires a GCP project ID via `--project`. Network tags and labels synced.

```bash
purple provider add gcp --token /path/to/sa-key.json --project my-project --regions us-central1-a
```

### Hetzner

API token. Page pagination. Labels synced as tags.

```bash
purple provider add hetzner --token YOUR_TOKEN
```

### Linode (Akamai)

API token. Page pagination. Private IPs filtered.

```bash
purple provider add linode --token YOUR_TOKEN
```

### NetBox

Syncs devices and virtual machines from a self-hosted NetBox instance. Both object types are fetched in one sync; device and VM ids get a `device-`/`vm-` prefix so they never collide.

**Requirements:**
- URL must start with `https://` (validated)
- Toggle Verify TLS off (TUI) or pass `--no-verify-tls` (CLI) for self-signed certificates
- Auto-sync disabled by default
- Objects need a name and a primary IP (or an address on the chosen interface) to sync; the primary IPv4 (or IPv6) becomes the HostName unless an interface is set

**Authentication:** an API token from your NetBox user profile. Both token forms work and are detected automatically: v2 tokens (`nbt_...`, sent as `Authorization: Bearer`) and classic tokens (sent as `Authorization: Token`). A token with an allowed-IPs restriction must include the machine purple runs on; behind a proxy or dual-stack listener NetBox may see the IPv6-mapped form (`::ffff:10.0.0.5`), so allow that shape too when a correct-looking entry still gets a 403.

**Filter:** the Filter field takes raw NetBox query parameters, applied to both the devices and the virtual machines endpoint. The default is `status=active`. Combine anything NetBox can filter on: `tag=ssh&site=ams1`, `role=server`, `cf_env=prod`. Multiple `tag=` values are AND; use `tag__any=` for OR. NetBox silently ignores parameters that do not apply to an endpoint, so one filter string safely drives both. That also means a typo in the filter fails silently and syncs everything, so check the host count after changing it.

**Interface:** set Interface (for example `mgmt0`) when SSH should go to the address on a management interface instead of the primary IP. purple reads the IP addresses assigned to that interface on each device and VM. Only addresses with status `active`, `dhcp` or `slaac` count. Shared roles (`anycast`, `vip`, `vrrp`, `hsrp`, `glbp`, `carp`) are skipped. IPv4 comes before IPv6 and the lowest address wins. A host without a usable address on the interface keeps its primary IP, so a typo in the name never removes hosts. The token needs read access to IPAM IP addresses.

**SSH port:** set SSH Port when your NetBox hosts listen on another port than 22. New hosts get it on sync. A later change moves existing hosts along. A Port you set by hand on one host stays as it is. Clearing the field leaves existing ports alone; new hosts then use 22.

TUI: press `S`, pick **NetBox**, fill URL and Token, then Tab past the required fields for Filter, Interface, SSH Port and the other options. CLI:

```bash
purple provider add netbox --url https://netbox.example.com --token nbt_YOUR_TOKEN
purple provider add netbox --url https://netbox.example.com --token-stdin --filter "status=active&tag=ssh"
purple provider add netbox --url https://netbox.example.com --token-stdin --interface mgmt0 --ssh-port 2222
purple provider add netbox --interface "" --ssh-port ""   # clear both, keeps the stored URL and token
```

Tag slugs become provider tags. Device metadata: site (location), role, platform (os), device type and status. VM metadata swaps device type for the cluster name.

### Oracle Cloud Infrastructure (OCI)

Multi-region sync. Reads `~/.oci/config` (the standard OCI CLI configuration file containing your tenancy, user and key path) for authentication. RSA-SHA256 HTTP Signature request signing (OCI's authentication method where each HTTP request is signed with your private RSA key).

**Compartment sync:** Recursive. Point at a tenancy or compartment OCID and all sub-compartments are included automatically.

**Required IAM policy:**
- `read instance-family` in tenancy
- `read virtual-network-family` in tenancy
- `inspect compartments` in tenancy

Freeform tags synced (defined_tags ignored).

```bash
purple provider add oracle --token ~/.oci/config --compartment ocid1.compartment.oc1..aaa --regions eu-amsterdam-1
```

**Profiles:** purple reads the `[DEFAULT]` profile unless you name another one. Profile names are case-sensitive.

```bash
purple provider add oracle --token ~/.oci/config --profile ADMIN_USER --compartment ocid1.compartment.oc1..aaa
```

In the TUI the Profile field is a picker. Set Token to your OCI config file, then press `Space` on Profile and purple lists the profiles in that file. Picking one also fills in that profile's region when Regions is still empty. Leave the field empty to use `[DEFAULT]`.

A key the profile does not set is read from `[DEFAULT]`, the way the OCI SDKs do it. A profile that only sets `user`, `fingerprint` and `key_file` shares the tenancy and region of `[DEFAULT]`:

```ini
[DEFAULT]
tenancy=ocid1.tenancy.oc1..aaa
user=ocid1.user.oc1..bbb
fingerprint=aa:bb:cc
key_file=~/.oci/default.pem
region=eu-amsterdam-1

[ADMIN_USER]
user=ocid1.user.oc1..ccc
fingerprint=dd:ee:ff
key_file=~/.oci/admin.pem
```

To sync two profiles side by side, add a second Oracle config from the provider list with `a` and give each its own profile.

**What purple does not do for you:** a profile that signs in with `security_token_file` (from `oci session authenticate`) is reported by name, because purple signs with an API signing key. The `OCI_CLI_PROFILE` environment variable is not read, so which tenancy purple syncs depends only on the profile saved with the provider. A key whose value runs over several lines, which happens when the next line is indented deeper, is reported by name. Give every line the same indentation.

### OVHcloud

OVH Public Cloud instances. Multi-region sync via the OVH API.

**Authentication:**

1. Create API credentials at https://eu.api.ovh.com/createApp (or ca/us equivalent)
2. Generate a consumer key with read access to `/cloud/project/*`
3. Find your Public Cloud project ID in the OVH control panel

Token format: `app_key:app_secret:consumer_key` (colon-separated).

```bash
purple provider add ovh --token APP_KEY:APP_SECRET:CONSUMER_KEY --project PROJECT_ID
```

In the TUI, press Space on the Endpoint field to pick EU, CA or US (defaults to EU).

Metadata synced: region, type (flavor), image, status.

### i3D.net

Dedicated/game servers and FlexMetal on-demand bare metal. Both product lines are synced in a single operation.

**Authentication:**
1. Generate an API key at https://customer.i3d.net (Profile > API Keys)
2. Optionally restrict the key to specific IP ranges

```bash
purple provider add i3d --token YOUR_API_KEY
```

Dedicated servers use `host-` prefix for IDs, FlexMetal uses `flex-` prefix. Dedicated server metadata includes category and CPU specs. FlexMetal metadata includes location, instance type, OS and status. FlexMetal tags are synced as provider tags.

### TransIP

TransIP VPS instances. Supports two authentication methods.

**Option 1: RSA Private Key (recommended)**
1. Generate API credentials in the TransIP control panel (Account > API)
2. Download the RSA private key file
3. Use format `LOGIN:/path/to/private.key`

**Option 2: Pre-generated Bearer Token**
1. Generate a token in the TransIP control panel
2. Use the token directly

**CLI:**
```bash
purple provider add transip --token LOGIN:~/.transip/key.pem
# or with pre-generated token:
purple provider add transip --token YOUR_BEARER_TOKEN
```

Native VPS tags are synced as provider tags.

### Leaseweb

Dedicated servers and public cloud instances. Both product lines are synced in a single operation.

**Authentication:**
1. Generate an API key at https://secure.leaseweb.com/api-client-management/

```bash
purple provider add leaseweb --token YOUR_API_KEY
```

Dedicated servers use `bm-` prefix for IDs, cloud instances use `cloud-` prefix. Dedicated server metadata includes location (datacenter site), specs (CPU and RAM) and delivery status. Cloud instance metadata includes region, instance type, OS image and state.

### Proxmox VE

Syncs QEMU VMs and LXC containers. VMs with QEMU guest agent installed show actual OS info (e.g. "Debian GNU/Linux 13 (trixie)") instead of generic kernel version. Guest agent and LXC interface detection for IP resolution.

**Requirements:**
- URL must start with `https://` (validated)
- `--no-verify-tls` for self-signed certificates
- Auto-sync disabled by default

```bash
purple provider add proxmox --url https://pve:8006 --token user@pam!token=secret
purple provider add proxmox --url https://pve:8006 --token TOKEN --no-verify-tls
```

### Scaleway

Multi-zone sync across Paris, Amsterdam, Warsaw and Milan (10 zones total).

```bash
purple provider add scaleway --token YOUR_TOKEN --regions fr-par-1,nl-ams-1
```

### Tailscale

Dual mode:
- **Without a token**: uses local `tailscale status --json` CLI (peers only, excludes self-node)
- **With a token**: uses the Tailscale HTTP API

API keys (`tskey-api-*`) use HTTP Basic auth. OAuth tokens use Bearer auth. Tags synced (`tag:` prefix stripped). IPv4 (100.x) preferred over IPv6.

```bash
purple provider add tailscale                            # local CLI
purple provider add tailscale --token tskey-api-YOUR_KEY # API
```

### Teleport

No API token. purple talks to the local `tsh` CLI and reuses your Teleport session.

**Setup**

1. Install `tsh` ([Teleport docs](https://goteleport.com/docs/connect-your-client/tsh/)) and log in: `tsh login --proxy=teleport.example.com --user=you`. Check with `tsh status`.
2. Add the provider. TUI: press `S`, pick **Teleport**, press `Enter`, type the Teleport login (`root`, `ubuntu`) in the User field, `Enter` to save. Or from the CLI:

   ```bash
   purple provider add teleport --user root
   ```

3. Sync: press `s` on the Teleport row in the provider list or run `purple sync teleport`. Auto-sync on startup is on by default; toggle it in the form.
4. Your nodes now show up as `tp-<node>` hosts. `Enter` connects through the Teleport proxy, file transfer, snippets and container management work the same way.

**How it works**

Every sync runs `tsh status --client`, `tsh config` and `tsh ls --format=json` for the cluster you are logged in to. Each node lands in `~/.ssh/config` as a normal host with the transport `tsh config` prescribes: `ProxyCommand tsh proxy ssh ...`, `IdentityFile`, `CertificateFile` and `UserKnownHostsFile` under `~/.tsh`. Nothing else has to be set up for plain `ssh` to reach the node.

- Node labels and command labels become provider tags (`env:prod`, `arch:x86_64`). Your own tags stay editable
- Detail panel shows the cluster, the node address and `type: openssh` for agentless nodes
- Port follows the node's own address: Teleport agents on 3022, agentless OpenSSH nodes on 22, reverse-tunnel nodes fall back to the `Port` from `tsh config`
- The provider user is the Teleport login. Leave it empty to use your local username, like `tsh ssh` does
- Set an IdentityFile on the provider only if you want it to replace the tsh-managed key
- Ping shows these hosts as proxied: there is nothing to probe directly, `tsh` opens the connection

**Session expiry and clusters**

- When your certificate expires, sync stops with a "run tsh login" message instead of waiting on a prompt. Log in again and sync
- Connecting with an expired certificate makes `tsh proxy ssh` ask you to log in, the same as `tsh ssh` would
- purple syncs the cluster `tsh` is currently logged in to. Logging in to a different cluster and syncing marks the previous cluster's nodes stale (they are no longer in `tsh ls`); switch back and sync to revive them

### UpCloud

API token. Offset pagination with N+1 detail requests.

```bash
purple provider add upcloud --token YOUR_TOKEN
```

### Vultr

API token. Cursor pagination.

```bash
purple provider add vultr --token YOUR_TOKEN
```

# VaultCore | Desktop feasibility study

Working design 1.0. Windows first. No implementation or security guarantees are implied.

# Part 1 - Project proposal

## A private media library that travels

Can Framefind keep a collection private on disk, play it without exposing a drive, and still send one selected clip to ComfyUI?

### The proposal
Build a small, reusable Windows prototype called VaultCore. Framefind would be its first client. An existing vault product would handle encryption. VaultCore would decide when a profile opens, which files a client can read, and when that access ends.

### A typical session
**01  |  Choose a profile.** Ordinary libraries keep working as they do today. A protected profile starts locked, even after a restart. Enter its password to search, view thumbnails and scrub through a video. A locked profile can use a neutral label and reveal no previews or counts.

**02  |  Process one clip.** Pick a video for ComfyUI. Give that job a separate encrypted working drive containing only its approved inputs. Review the result, then import it into the protected profile. The main collection stays outside Explorer.

**03  |  Walk away.** Switching profiles, locking Windows or reaching the idle limit ends access. If a job still holds a file open, Framefind explains what is blocking the lock. It displays “Locked” only after confirming that access has ended.

> The owner must be able to leave. Export one item or the entire library, with original filenames, folders and file contents. Recovery must work even if Framefind disappears.

### What success looks like
A second, tiny application can open a test vault through the same interface. A separate recovery tool can restore every test file. Neither needs Framefind installed. No personal collection is involved in the experiment.

## Reuse the vault. Test the gaps.

The first deliverable is a decision backed by a working experiment. A finding that an existing tool is sufficient is a successful outcome.

### Three approaches worth comparing
**Cryptomator as a mounted drive.** Start here for a baseline. It has per-vault passwords, recovery keys and mobile clients. Ordinary applications can browse an unlocked drive. That limits its fit for a main library and makes it interesting for temporary work. [1-3]

**Cryptomator through an application.** Test its Java CryptoFS library behind a small local helper. This could let Framefind read selected bytes without publishing a drive. Confirm Windows support, performance and distribution terms before adopting it. [4-5]

**A separate working volume.** Keep Option C for ComfyUI. A job gets a short-lived encrypted workspace that behaves like a disk. Other permitted processes may also read it during the job. Windows, plug-ins and render tools can leave copies elsewhere. [6]

### What the study should settle
Can a long clip start and seek quickly without a full decrypted copy? Can the search index, thumbnails and face data stay protected? Can an interrupted export resume safely? Does the workspace actually close after a crash?

### Scope for the first round
Use synthetic media on one Windows PC. Test playback, recovery, locking, a small database and a single processing job. Defer quick PIN access, Windows Hello, multiple drives, mobile apps and synchronization. Preserve the option to export a smaller collection for a phone.

> Keep test data private and development separate from Framefind. If only a mounted main library works, bring that trade-off back to the owner before proceeding.

# Part 2 - Codex implementation brief

## Start in a clean workspace

For a fresh Codex desktop session. This is a feasibility study. Treat every proposed capability as unverified until demonstrated.

### Assignment
Read AGENTS.md and this document. Carry out a Windows proof of concept in this isolated checkout. Do not modify the installed Framefind application. Record what ran, what failed, what is blocked and what would change your recommendation. Do not assume access to earlier chats, saved credentials, services or particular tools.

### Establish the boundary first
**Environment.** Reference host is Windows x64. The public Framefind snapshot targets Python 3.13, PyAV, Pillow, SQLite, FFmpeg and local services. Record actual versions. The vault must work without a GPU. Check for existing vault tools, Java, WinFsp and free space without enumerating personal folders.

**Workspace.** Use this repository as a standalone project. Keep raw runs under .local/ outside version control. Use a project-local environment. Pin and record dependencies and upstream release sources. Keep test data, credentials, traces and generated keys outside version control. Do not push experiment results.

**Safety.** Use newly generated fixtures only. Do not open personal libraries, existing vaults, real profiles, media, face data, logs, or any existing ComfyUI input or output directory. No real passwords, external uploads, global settings changes, driver installs or privileged operations. If blocked, mark that experiment blocked and continue independent tests.

### First run
Create a run-specific scratch root and record its ownership. Refuse symlinks, junctions, unexpected mounts and paths escaping that root. Generate two vaults, A and B, with independent disposable secrets. A second process must be able to check the locked state without holding a key.

> Deliver a measured go, conditional go, or no-go. Stop before production integration, real-data migration, or changes to the public MIT repository.

## Trace every copy of the data

Use the sanitized public snapshot as a read-only reference [8]. Work from test doubles or a separate disposable copy. Recheck these integration points if the version differs.

### Framefind integration map
**profiles.py and app.py.** A shared lease coordinates requests and workers. Profile switching rotates an epoch and session token. Extend that pattern to lock, invalidate old media URLs, clear previews, reject stale tabs and drain readers. The Python server survives a closed browser tab.

**library.py and faces.py.** Each profile has a SQLite index with paths, labels, captions, thumbnails, scene vectors and face crops. Search and indexing read this data. Existing profile configuration, job records, aliases, cache files, WAL and shared-memory sidecars all need a protection decision. Use synthetic rows instead of real identities.

**editor.py, optimizer.py and recycle.py.** Existing logic assumes paths, temporary exports, preview files, replacement backups and the Windows Recycle Bin. Block unsupported actions in protected mode. Never silently use an ordinary temporary folder or recycle a decrypted original.

**worker.py, workflows.py and framefind_bridge.py.** Local jobs use JSON tickets containing paths. The bridge opens media by filename. Bind tickets to a job and session, minimize their contents and expire them on lock. Test the bridge against the job workspace only. Do not reuse a live queue.

### Trust model
Protect against someone copying a locked vault, another casual user browsing files, and stale clients after a lock. A process authorized to process clear media can copy it. A compromised OS, a debugger with equal privileges, an administrator or screen capture is outside the guarantee.

> Include the web player, Ollama, ComfyUI, custom nodes, browser cache, Windows indexing, crash reports and backup tools in the data-flow review. Record residual exposure, including file sizes and timestamps. [2, 6]

## Choose a backend with evidence

Keep policy and storage separate. The provider owns the format and all cryptographic operations. VaultCore owns session lifecycle, access checks, export and workspace coordination.

### Candidate order
**A. Mounted baseline.** Check current Cryptomator desktop and CLI releases. Test actual Windows mount and unmount behavior. The CLI documents password input via stdin and a local WebDAV fallback. A mount or general-purpose WebDAV endpoint fails the private-library criterion if another client can browse it. [1, 4]

**B. Direct reader.** Try CryptoFS in a narrowly scoped helper using its supported Java APIs. Test opening an existing compatible vault, reading at an offset, listing through an authorized session and closing handles. Avoid exporting a drive or generic file server. Check the current AGPL terms and dependencies. A separate process alone does not settle licensing. [5]

**C. Job workspace.** Evaluate a separate disposable vault or VeraCrypt volume if already available. A backend can pass this role while failing B. If B fails, compare rclone crypt or cppcryptfs only against the unmet requirements. Document mount visibility and disk caches. Do not invent a replacement format. [6, 9-10]

### Proposed contract
**Session.** unlock(profile) returns an opaque, short-lived handle. list, stat and read_range require that handle and an authorized item ID. lock revokes it. Never accept caller-supplied arbitrary file paths. Use authenticated local IPC with restrictive permissions and a separate capability per client.

**Transfer.** import_copy, export_one, export_all and verify operate on explicit destinations. open_job and close_job restrict access to approved inputs and outputs. Make cleanup idempotent. No long-lived plaintext secrets in arguments, logs, browser storage, tickets or process environment.

> Use vendor-supported key management and recovery. No custom cipher, password derivation, short PIN as the vault key, or credential caching in the first study. Verify license and runtime requirements before bundling anything.

## Prove playback and isolation

Run the same fixture, workload and measurement method for each candidate. Keep the mounted baseline distinct from the private reader.

### Fixtures and controls
Generate short clips, a seekable 10-minute H.264 MP4 with audio and visible timecode, PNG and JPEG stills, nested folders, duplicate basenames, Unicode names and an empty file. Include a file above 4 GiB if space permits. Use distinct canary strings for A and B. Record relative paths, sizes and SHA-256 digests in a disposable manifest. Keep an untouched synthetic source.

### T1  |  Unlock and isolation
Test cold start, wrong password, successful unlock, two clients and switching A to B. Try a stale session, stale preview URL, cross-profile item ID and a second unprivileged reader. Reject path traversal, links and unapproved requests. A locked view reveals no names, previews or counts beyond the chosen public label.

### T2  |  Seek and sustained reads
Compare plaintext with each backend. Exercise HTTP byte ranges, open-ended and suffix reads, invalid ranges and cancellation. Verify returned bytes against the fixture and decoded timecodes after 30 deterministic seeks across the clip. Measure first frame, median and p95 seek time, throughput, peak memory and scratch writes. Repeat three times and separate cold from warm results.

**Provisional targets.** First frame within 2 seconds, warm p95 seek below 750 ms and sustained reads above twice the fixture bitrate on local SSD. Report ratios to plaintext. No whole-file plaintext staging or memory growth proportional to the video. Treat targets as design goals subject to review.

### T3  |  Protected index
Exercise two readers and a writer, search, checkpoint, interruption, reopen and integrity_check. Verify committed rows. Inspect the test DB, journals, sidecars and temp storage for synthetic markers. SQLite WAL requires shared memory and locking. Avoid network mounts for WAL. If unsafe, evaluate an established encrypted SQLite provider separately. [7]

## Exercise failure and recovery

A functional player is only one result. The recovery path and the behavior of a partially locked system determine whether a real pilot is defensible.

### T4  |  Option C processing
Begin with a mock consumer. Then, only in an isolated disposable ComfyUI instance, process one synthetic clip. Use a separate port, job-specific encrypted workspace and dedicated input, output, user, temp and cache locations within that workspace. Verify resolved paths before launch. Disable external nodes and networking unless explicitly required and approved.

Give the job only its staged input. Export one frame, verify the result, import it back into the test vault, close handles and unmount. Check for workspace exposure to another local process. Test cancellation, a held handle and a crash. A mock pass cannot substitute for a real bridge pass.

### T5  |  Lock and crash
Test idle timeout, manual lock, simulated Windows lock, profile switch and server restart. Stop new work, revoke sessions, cancel or drain active readers, clear browser views, close the DB and release the mount. A busy workspace must show “Lock pending” or “Lock failed”. After process termination, detect orphaned mounts before admitting a new session. Never force-unmount a live writer.

### T6  |  Recovery and exit
Using only a copy of the test vault, demonstrate ordinary password access and vendor recovery in a fresh environment without Framefind. Export one item, then the whole tree into a new destination. Verify exact relative paths, counts, sizes and hashes. Export application metadata separately in documented JSON and test re-import of tags, aliases and favorites.

Interrupt a copy, simulate insufficient space, add a conflicting destination and test a damaged disposable copy. Resume with verification. Preserve both source and prior destination. Never delete originals. Disabling encryption is a later, explicitly approved operation.

> Treat recovery keys as equivalent to full access. A recovery key cannot replace backups. Keep test secrets separate from reports and screenshots. [3]

## Return a decision the owner can use

Separate measured behavior from documentation, assumptions and blocked tests. A reproducible negative result is useful.

### Expected handoff
**REPORT.md** should start with a one-paragraph recommendation. Compare mounted baseline, direct reader and job workspace by access exposure, recovery, seek performance, SQLite behavior, operational complexity, platform coverage and licensing.

**Evidence** should include an architecture decision record, a data-flow diagram, a risk register, dependency versions, sanitized measurements and a T1-T6 checklist. Mark each result pass, fail, blocked or untested. For every failure, include reproduction steps and the smallest next experiment.

**Reproduction** should include a small CLI or test harness independent of Framefind, fixture generator, automated checks and a Windows runbook. Explain how to confirm all test mounts are closed. Keep raw traces, dumps, test vaults, local paths, keys and passwords out of shared deliverables.

### Decision rules
**Go to a synthetic pilot** only if isolation, byte correctness, lock behavior, independent full recovery and the protected index all pass. The real ComfyUI test must pass before enabling that integration. Quantify any performance misses.

**Conditional go** if a specific integration or target remains unresolved. Identify the feature to keep disabled. A mount-only design needs an explicit owner decision about visibility. A mock-only run leaves ComfyUI unverified.

**No-go for real data** on any unexplained plaintext copy, corrupted restore, unauthorized read, misleading lock state or unresolved key custody. Record the safest fallback and stop. No outcome here authorizes real migration.

> Follow-up topics: device-bound Windows Hello quick unlock after full authentication, multi-drive storage and portable encrypted subsets. Preserve independent password recovery across hardware changes. Mobile sync and network serving remain out of scope.

## Sources and launch instructions

These sources establish the starting hypotheses. Check current releases and licenses during the study. The references do not certify the implementation.

### Primary references
- [1] [Cryptomator - accessing and locking vaults](https://docs.cryptomator.org/desktop/accessing-vaults/)
- [2] [Cryptomator - security target and visible metadata](https://docs.cryptomator.org/security/security-target/)
- [3] [Cryptomator - password and recovery key](https://docs.cryptomator.org/desktop/password-and-recovery-key/)
- [4] [Cryptomator CLI - mount providers and password input](https://github.com/cryptomator/cli)
- [5] [CryptoFS - Java provider, API and license](https://github.com/cryptomator/cryptofs)
- [6] [VeraCrypt - data leaks outside a mounted volume](https://veracrypt.io/en/Data%20Leaks.html)
- [7] [SQLite - write-ahead logging and shared memory](https://sqlite.org/wal.html)
- [8] [Framefind - sanitized source snapshot, commit 9495a4b](https://github.com/lukefavret/framefind/tree/9495a4bcf572f35cc92007c1d7c08390f3244057)
- [9] [rclone crypt - encrypted storage backend](https://rclone.org/crypt/)
- [10] [cppcryptfs - Windows filesystem alternative](https://github.com/bailey27/cppcryptfs)

### Start the next session
Open the VaultCore checkout as a standalone Codex desktop project. Start a fresh chat and paste START_HERE.md. If only file attachments are available, attach AGENTS.md and DESIGN.md alongside that prompt.

### First message
> Read AGENTS.md and DESIGN.md. Start the VaultCore feasibility study in this isolated checkout using synthetic fixtures only. Inventory prerequisites, record the trust boundaries and test the lowest-risk baseline first. Continue through the independent experiments and deliver a measured recommendation. Keep live apps and personal files untouched. Do not push results.

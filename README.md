# Mod Scanner Updater

Scan Minecraft Java Edition mod `.jar` files for matching CurseForge projects and
check for newer files for a selected game version, mod loader, and release channel.
Review the results, download individual updates, or create a `mods.zip` bundle in
your browser.

The application is a browser-based client. It calculates fingerprints locally and
uses a separately deployed backend for protected session handling and CurseForge
requests.

## Features

- Select a Minecraft Java Edition version, mod loader, and release channel.
- Select multiple `.jar` files or drag and drop them into the upload area.
- Calculate file fingerprints in the browser to match mods more reliably than by
  filename alone.
- Find matching CurseForge mods and look up files for the selected filters.
- Review results in three groups:
  - **Updates available** — a newer compatible file was found.
  - **Already up to date** — no newer file was found in the selected channels.
  - **Unable to fetch** — the mod could not be matched or no suitable file was
    available.
- Download a latest file individually.
- Create `mods.zip` with all selected mods, replacing only those with an available
  update.
- Create a ZIP containing updates only.
- View scan queue activity and test backend availability.
- Use the interface in Thai or English.
- Verify access with hCaptcha before using protected backend operations.

## How to Use

1. Open the application and complete the hCaptcha challenge if prompted.
2. Select the target Minecraft version, loader, and release channel.
3. Add one or more installed `.jar` files using the file picker or drag and drop.
4. Select **Check updates** and wait for fingerprinting and matching to finish.
5. Review the update, up-to-date, and unable-to-fetch results.
6. Download individual files or choose a ZIP download option.

Only `.jar` files are accepted. Unsupported files are skipped and reported.

### Download options

**Download All** creates a ZIP of the selected JAR files. If a compatible update
is available, the updated file replaces that mod's original JAR in the bundle.
Otherwise, the original JAR is retained.

**Download Updates Only** creates a ZIP containing only files marked as having an
available update. Original files without an update and files that could not be
matched are not included.

ZIP files are assembled in browser memory and downloaded as `mods.zip`. Large
archives may be limited by browser memory or ZIP32 format limits.

## Supported filters

The interface supports these mod loaders:

- Forge
- NeoForge
- Fabric
- Quilt

Release channel choices include Release, Beta, Alpha, and combinations of those
channels. File availability depends on what mod authors have published for the
selected Minecraft version and loader. A selectable version/loader combination
does not guarantee that a compatible file exists.

The client version list currently covers Minecraft Java releases down to 1.20.1.

## Privacy and Security

- Original JAR files are read and fingerprinted in the browser; their contents are
  not uploaded to the backend for fingerprint matching.
- After CAPTCHA verification, the client sends a session identifier and basic
  device information to the backend. Scan requests also send the information
  needed to look up matching mods and files.
- The CurseForge API key and hCaptcha secret must be kept on the backend. Never
  put private credentials in this HTML file or other browser-delivered code.
- The public hCaptcha site key and backend URL are client-side configuration.
- The application checks provider metadata and download responses, but it does not
  guarantee that a mod is safe, malware-free, or compatible with a particular
  modpack. Review files and keep backups before replacing installed mods.

See the backend's own privacy and retention policy for details about server-side
session, device, and request data.

## Repository Contents

```text
.
├── mod-scanner-updater-by-Mattrixthai9911.html
└── README.md
```

The HTML file contains the interface, styling, Thai and English text, fingerprint
and scan logic, backend integration, download handling, and ZIP generation. This
repository does not currently include a separate build system or package manifest.

## Configuration

The browser configuration is defined in the JavaScript section of
`mod-scanner-updater-by-Mattrixthai9911.html`. In particular:

- `BACKEND_BASE_URL` specifies the deployed backend URL.
- `HCAPTCHA_SITEKEY` specifies the public hCaptcha site key.
- `MINECRAFT_GAME_ID` identifies Minecraft in CurseForge.
- `RELEASE_TYPES` maps the UI channel choices to CurseForge release types.

Use the correct backend URL and hCaptcha site key for your deployment. Configure
the hCaptcha allowed domains and backend CORS policy to include the frontend
origin. The matching hCaptcha secret, CurseForge API key, Redis credentials, and
other private values belong in backend configuration only.

## Run Locally

This is a static HTML client. A local HTTP server is recommended instead of
opening the file directly with a `file://` URL.

With Python:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080/mod-scanner-updater-by-Mattrixthai9911.html
```

The client still requires a reachable backend, valid hCaptcha configuration, and
appropriate CORS settings. Local functionality that depends on those services
will not work until they are configured.

## Deployment

The HTML client can be hosted on a static hosting service or web server. Before
deploying:

1. Configure the production `BACKEND_BASE_URL`.
2. Configure the public hCaptcha site key and allowed frontend domains.
3. Configure the backend's matching hCaptcha secret and CurseForge API key as
   server-side secrets.
4. Allow the frontend origin in backend CORS settings.
5. Use HTTPS.
6. Test CAPTCHA verification, backend health, scanning, and both download modes
   from the deployed site.

Do not commit API keys, secrets, credential-bearing Redis URLs, or production
environment files containing secrets.

## Backend Dependencies

The frontend expects a separately deployed backend to handle protected operations,
including CAPTCHA/session verification, queue management, fingerprint matching,
CurseForge API requests, and download assistance. Backend and Redis availability
are required for the corresponding features.

The exact backend endpoints and deployment configuration are not included in this
repository. Configure the backend to validate sessions and CAPTCHA tokens, apply
request limits, handle provider errors, and keep private API credentials out of
client responses.

## Troubleshooting

### CAPTCHA does not load or verify

Check the public site key, allowed domains, backend secret, verification endpoint,
and network access to hCaptcha. Browser extensions or content blockers may also
prevent the challenge from loading.

### Backend connection fails

Check `BACKEND_BASE_URL`, backend deployment status, HTTPS, CORS, network access,
and Redis/backend health. Use **Test backend** in the interface to check service
availability.

### A JAR cannot be matched

The file may not be indexed by CurseForge, may come from another provider, or may
have been modified. Matching is based on provider fingerprint data, not only the
file's name.

### No compatible update is found

Check the selected Minecraft version, loader, and channel. The mod author may not
have published a file for that combination.

### A download or ZIP fails

Check backend and provider availability, browser download permissions, available
memory, and ZIP32 size limits. A provider may restrict or temporarily fail a
download.

## Limitations

- Results depend on fingerprint matches and file metadata available from
  CurseForge.
- Not every mod or distribution is hosted or indexed on CurseForge.
- A newer file is not necessarily suitable for every modpack; check dependencies
  and compatibility yourself.
- The application does not install mods into a Minecraft directory.
- ZIP generation uses browser memory and may not be suitable for very large
  collections.
- Backend, Redis, hCaptcha, network, and provider outages can interrupt scans or
  downloads.
- The application does not certify downloaded files as safe.

## Contributing

Contributions for accessibility, localization, browser compatibility, error
handling, documentation, and scan/download behavior are welcome. Before
contributing, test both languages, file selection, update and no-update results,
and individual and ZIP downloads. Keep private credentials out of source files.

## License

No license file is currently included in this repository. Until a license is
added, default copyright rules apply; this README does not grant permission to
use, copy, modify, or distribute the project.

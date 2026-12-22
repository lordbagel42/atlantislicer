# atlantislicer

The Hack Club deployment of [orca-cloud](https://github.com/lordbagel42/orca-cloud) at https://orca.hackclub.dev. It is API only: no web UI. Host apps embed the slicer with `@orca-cloud/react` and call this API through their own server with a key.

The slicer, the library and the server live in the `orca-cloud` submodule. This repository holds only the deployment config, and it is the place to fork from if Hack Club needs its own changes.

## What runs

[vercel.json](vercel.json) defines one service: the `orca-cloud/apps/server` Dockerfile on Vercel's Container Runtime. Every path goes to it.

- Every route except `GET /healthz` needs `Authorization: Bearer <key>`.
- The keyless `/api` alias is off.
- The fixed-preset `POST /v1/jobs?preset=…` answers 403. Callers configure slices with `/v2`.
- Keys live in a Vercel Global Config store. Each key gets its own jobs, configurations and limits.

## Set up the Vercel project

1. Clone with submodules: `git clone --recurse-submodules https://github.com/lordbagel42/atlantislicer`.
2. In the Hack Club Vercel team, create a project from this repository. Leave the root directory at the repository root.
3. Connect a **private** Blob store to the project. This sets `BLOB_READ_WRITE_TOKEN`. A public store does not work: every model upload then fails with 503.
4. Connect a Global Config store to the project. This sets `EDGE_CONFIG`.
5. Set these environment variables for Production:

   | Variable | Value |
   | --- | --- |
   | `PORT` | `8080` |
   | `HTTP_BIND` | `0.0.0.0:8080` |
   | `DATA_DIR` | `/tmp/data` |
   | `REQUIRE_KEY_EVERYWHERE` | `1` |
   | `DIRECT_API` | `0` |
   | `DISPATCH_URL` | `https://orca.hackclub.dev` |
   | `SLICE_WORKERS` | `2` |
   | `MAX_PENDING` | `12` |
   | `MAX_RETAINED` | `48` |

   Do not set `OPEN_WEB_API`.
   `DISPATCH_URL` makes Vercel start more instances when many slices run at once.
   Also set **Settings → Functions → Function CPU** to Performance (2 vCPU, 4 GB). OrcaSlicer uses the second CPU.
6. Add the domain `orca.hackclub.dev` to the project.
7. Deploy: `vercel deploy --prod`, or push to `main` when the Git integration is on.
8. Check the deployment. `curl https://orca.hackclub.dev/healthz` must answer 200. `curl https://orca.hackclub.dev/v2/profiles/vendors` must answer 401.

## Manage keys

The live project is `orca` in the Hack Club team. Its private Blob store is `orca-jobs`, and its Global Config store is `orca_keys`.


Run the script from the submodule. Each key is printed once. Changes take effect within 10 s, without a redeploy.

```sh
cd orca-cloud
pnpm install
export VERCEL_TOKEN=… EDGE_CONFIG_ID=ecfg_q6crdwgdsudulztpxqufhqioihko VERCEL_TEAM_ID=team_gUyibHqOWrQfv3PDfEUpB45J
pnpm keys create my-app
pnpm keys list
pnpm keys revoke my-app
pnpm keys delete my-app
```

## Use a key in a host app

Keep the key on the host app's server. Forward the library's requests with `createOrcaForwarder`, and point `<OrcaSlicer>` at that route. See [orca-cloud/examples/embed](orca-cloud/examples/embed) for a complete host app.

## Update orca-cloud

```sh
git -C orca-cloud fetch origin
git -C orca-cloud checkout <commit>
git add orca-cloud
git commit -m "chore: update orca-cloud"
```

Vercel builds the commit that the submodule points to. That commit must exist on GitHub.

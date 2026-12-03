# AGENTS.md

Guidance for AI coding agents writing Go applications that call the Notehub
API with this SDK. To change the SDK itself, see
[Working on this repository](#working-on-this-repository).

- Module: `github.com/blues/notehub-go`, package `notehub`. It is generated
  from the Notehub OpenAPI spec.
- Notehub API: https://api.notefile.net
- Prefer retrieval to memory. Take every endpoint, method, parameter and model
  field name from this SDK's API reference (`docs/*.md` in the repository,
  linked below) or the Notehub API reference, never from training data.

## Install

```sh
go get github.com/blues/notehub-go
```

```go
import notehub "github.com/blues/notehub-go"
```

The module requires Go 1.26 or later.

## Authenticate

These examples authenticate with a Notehub personal access token (PAT),
created in Notehub under "API Access" in the user menu. Read it from the environment and
put it in the context of each call with `notehub.ContextAccessToken`.

```go
client := notehub.NewAPIClient(notehub.NewConfiguration())
ctx := context.WithValue(context.Background(), notehub.ContextAccessToken, os.Getenv("NOTEHUB_TOKEN"))
```

A PAT can do what its "Limit Access To" setting allows, chosen when the
token is created; the default is everything its user can do. Suggest the
narrowest setting that works, such as Viewer Privileges in One Project for
an app that only reads. Never commit a token or print it.

## Common calls

Each operation is a builder on a service in `client`, such as
`client.DeviceAPI`. Pass `ctx` and the path parameters, chain optional
parameters, then call `Execute()`. It returns the result, an `*http.Response`
and an `error`; operations with no response body omit the result. The
examples read the ProjectUID and DeviceUID from the environment, so ask the
user for both.

```go
projectUID := os.Getenv("NOTEHUB_PROJECT_UID")
deviceUID := os.Getenv("NOTEHUB_DEVICE_UID")
```

List a project's devices (`DeviceAPI.GetDevices`):

```go
devices, _, err := client.DeviceAPI.GetDevices(ctx, projectUID).PageSize(50).Execute()
if err != nil {
	log.Fatal(err)
}
for _, device := range devices.Devices {
	fmt.Println(device.Uid, device.ProductUid)
}
```

Fetch a project's events (`EventAPI.GetEvents`):

```go
events, _, err := client.EventAPI.GetEvents(ctx, projectUID).Files("sensors.qo").PageSize(100).Execute()
if err != nil {
	log.Fatal(err)
}
for _, event := range events.Events {
	fmt.Println(event.GetDevice(), event.GetWhen(), event.GetBody())
}
```

To page through events, call `PageNum()` with 1, 2, ... until `events.HasMore`
is false. Don't use `Cursor()`: this client always sends `sortBy` and
`sortOrder`, and Notehub refuses a cursor combined with either.

Send data to a device by adding a Note to an inbound Notefile
(`DeviceAPI.AddQiNote`). Notecard receives it on its next sync:

```go
note := notehub.NoteInput{Body: map[string]interface{}{"led": true}}
req := client.DeviceAPI.AddQiNote(ctx, projectUID, deviceUID, "data.qi")
if _, err := req.NoteInput(note).Execute(); err != nil {
	log.Fatal(err)
}
```

## Don't

- Don't invent endpoints, methods, parameters or fields. If the API docs
  (`docs/`, linked below) don't list a name, it doesn't exist in this SDK.
- Don't hard-code a token, ProjectUID or DeviceUID. Read them from the
  environment or configuration.
- Don't copy a bare `context.Background()` from the examples in `docs/`. It
  sends no `Authorization` header, so Notehub rejects the call. Use the
  context from "Authenticate".
- Don't dereference optional model fields. They are pointers, and a missing
  one is `nil`. Use the getters, such as `GetWhen()`, or check for `nil`.
- Don't use `AddQiNote` for a `.db` Notefile; use `AddDbNote` or
  `UpdateDbNote`. `AddQiNote` is for inbound `.qi` Notefiles.
- Don't page through a whole project to find one thing. Filter with `Files()`
  (a comma-separated string), `StartDate()` and `EndDate()` (Unix seconds), or
  `DeviceUID()`, `FleetUID()`, `SensorUID()`, `EventUID()`, `SessionUID()` and
  `SerialNumber()`, which take slices.

## Docs and tools

- Notehub MCP, `https://mcp.notehub.io/mcp` (requires signing in to Notehub):
  work with a project's devices, events and data.
- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in): Blues
  docs, and `api_validate` for Notecard requests.
- Notehub API reference: <https://dev.blues.io/api-reference/notehub-api.md>.
  Any dev.blues.io page has a markdown twin: append `.md` to its URL.
- API docs: <https://github.com/blues/notehub-go/tree/main/docs>, one page per
  API service and model, with an example for every method. Devices, Notes and
  Notefiles are in `DeviceAPI.md`, events in `EventAPI.md`, and fleets,
  products and firmware in `ProjectAPI.md`.
- Where sources disagree, the generated code decides what this SDK accepts and
  returns, and the Notehub API reference decides what an endpoint does.

## Working on this repository

Only when changing this SDK's own source or templates:

- Follow [CONTRIBUTING.md](https://github.com/blues/notehub-go/blob/main/CONTRIBUTING.md).
- The Go files, `docs/` and `test/` are generated by openapi-generator from
  `openapi.yaml`; never edit them by hand. Change `openapi.yaml`, then run
  `./scripts.sh generate_and_format`. CI regenerates the SDK and compares it
  with what is committed. On a pull request from a branch of this repository
  it pushes any difference as a new commit; anywhere else, such as a pull
  request from a fork, it fails.
- `README.md`, `CONTRIBUTING.md` and this file are hand-written. CI also runs
  Prettier on the root Markdown files, so keep them Prettier-formatted.

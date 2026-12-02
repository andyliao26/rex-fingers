# Testing

## The scripts

| Script | Needs | Opens or overwrites |
| --- | --- | --- |
| `go test ./...` | Go | nothing |
| `sh scripts/smoke_test.sh` | Go; no Rex | nothing. Runs gofmt, vet, build, `go test -race`, and two 10 s fuzz runs. CI runs it on Ubuntu and macOS with `FUZZTIME=0`, which skips the fuzz runs. |
| `sh scripts/test_in_pane.sh` | a Rex server, `bin/rex-fingers`, `jq`, `pbcopy`; the plugin loaded in the running config for the `keys` case | opens sessions named `fingers-test`; **overwrites the clipboard** and does not put it back |
| `sh scripts/test_resources.sh` | the same, and `perl`; about 3 minutes | opens `fingers-test` sessions; saves the clipboard and puts it back as text, so a copied image is lost. It fails if hints are up in the app, and deletes `rex-fingers-*` temp files after a failed case. |

| `sh scripts/test_host_pane.sh` | `rex`, `bin/rex-fingers`, `jq`, `perl`; about 3 minutes | starts a second Rex server under `/tmp` and stops it; opens sessions only there; the copy goes to a file, so the clipboard is not touched |

Both live scripts take a filter: `sh scripts/test_in_pane.sh output` runs
the cases whose name contains "output". Build first: `go build -o
bin/rex-fingers .`.

## Test loop without a screen

An agent cannot see the overlay. Drive it through the Rex CLI. This loop
reads the floating pane, so the loaded config needs `overlay = "float"`;
`scripts/test_in_pane.sh` covers the default, `overlay = "pane"`:

```sh
S=$(rex new fingers-test --json | jq -r .session_id)
B=$(rex api call -s $S session.view '{}' | jq -r '.windows[0].layers[0].blocks[0].block_id')
sleep 1.5
rex send -s $S -b $B 'echo /tmp/a https://example.com' && rex send-key -s $S -b $B enter
sleep 1
rex do rex_fingers -s $S -b $B
sleep 2
OB=$(rex api call -s $S session.view '{}' | jq -r '.windows[0].layers[] | select(.kind!="tiled") | .blocks[0].block_id')
rex capture -s $S -b $OB --format=vt --trim | tail -3   # hints are visible as SGR sequences
rex send -s $S -b $OB a; sleep 1.5; pbpaste            # the first match
rex kill $S
```

In a session no app renders, the overlay stays 80x24 and the capture wraps
at column 80. That is a test artifact. Only a real key press in the app
sizes the overlay, so layout questions need the user's eyes or a
screenshot.

## A pane on a Rex host

`scripts/test_host_pane.sh` needs no host. A second server on this
machine has its own host ID, so the plugin takes its panes for a host's,
and the script's config adds 280 ms to every Rex call. It types into the
reader with the terminal's `write` method, as the app's keys arrive, and
checks after every case that no reader or writer is left, the focus is
on the pane, and the pane's VT is as before. It takes a filter: `sh
scripts/test_host_pane.sh killed`.

The cases run through the agent, which the test server's own `rex`
runs. `TEST_AGENT=false sh scripts/test_host_pane.sh` runs them with the
plugin's reader and writer, as on a host whose blocks have no `rex`. Run
both after a change to `host_run`. The cases named `substitute:` have a
script ask a size for the reader, as the app does once it has loaded a
block; the reader then takes the pane's place. Without that, as in
every other case, it stays a small float. The cases named `mode:` run
`host_keys = "mode"` with `keys=mode` on the call: there is no app, so
no mode is entered, and each key is a call of `rex_fingers_host_key`.
What the app does with the mode, its panel and its reload, needs a key
press in the app.

To time a real host without the app, load the plugin into a `rex do`
script and send its calls there: `rex -S HOST do SCRIPT -s SESSION -b
PANE`, where the script calls `setup` with a `copy_command` that writes
to a file, and then `rex.invoke("rex_fingers")`. A second `rex -S HOST
do` script finds the `fingers-reader` block and types the hint into it
with the terminal's `write`. REX-FACTS.md has the numbers of 2026-11-24.

It cannot show what the app does: whether the reader is visible, where
the app's own focus is, and the real round trip. For those, press the
key in the app on a host's tab. To see what a run holds up meanwhile,
invoke a hint action on a local pane once a second with `client.action` (see
"Press a key") and time each call.

## Draw in a pane by hand

`scripts/testdata/width-cases.txt` holds one line per character-width case:

```sh
S=$(rex new flag-probe --json | jq -r .session_id); sleep 1.5
B=$(rex api call -s $S session.view '{}' | jq -r '.windows[0].layers[0].blocks[0].block_id')
rex send -s $S -b $B 'clear; cat scripts/testdata/width-cases.txt' && rex send-key -s $S -b $B enter; sleep 1
rex block call -s $S -b $B format '{"format":"vt"}' | jq -j .content > /tmp/flag.vt
P=$(rex block call -s $S -b $B process | jq -r .foreground.pid)
go build -o bin/rex-fingers . && ./bin/rex-fingers draw --begin --pid $P --vt-file /tmp/flag.vt --rows 24 --cols 80
rex capture -s $S -b $B --format=text --trim | head -9   # every row: text, space, hint over the slash
./bin/rex-fingers restore --pid $P --vt-file /tmp/flag.vt --rows 24
rex kill $S
```

Take `--rows` and `--cols` from the block's `size` method; a headless
pane is not always 80x24.

## Press a key

A headless session has no app to enter a key mode. The `keys` case in
`scripts/test_in_pane.sh` checks ordinary keys through `client.key`
and invokes the registered mode actions through `client.action`.
It verifies the queued enter and exit actions, the copied value, and
the restored pane for both scopes.

## Checks

**Hint key mode.** The `config` case checks that the two triggers are
bound, the local mode is exclusive, and the plugin has no global bindings
for `client.key.forward`. In the app, verify that both triggers open
the hints, Escape cancels, and letters can start IME composition after
a pick or cancellation.

**Stale hints.** `draw --begin` as above, then `rex do rex_fingers_cancel
-s $S -b $B`. The pane must show no hint letters and `modes` must report
7 and 25 set. Only the restore tells, since a second draw paints the same
frame whether or not it recovered the first run. Capture to a new file
each time. A capture written over the first run's path is the painted
frame, and `recover` refuses it.

**Window scope.** `rex split -s $S -b $B --split=below --focus=false
--json` gives a second block, each gets its own capture and `--pane`
spec, and one `draw` call takes both. A `press --key` with the same specs
needs no client. Check that the hint letters differ between the panes,
that `press` reports the right `pane` index and clipboard text, and that
both panes are restored. Through Lua, `rex do rex_fingers -s $S -b $B
scope=window` draws the hints and stores the run. The hints stay until a
key press, `rex do rex_fingers_cancel`, or the trigger key restores the
pane.

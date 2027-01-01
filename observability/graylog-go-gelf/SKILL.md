---
name: graylog-go-gelf
description: Send a Go service's logs to Graylog as GELF over UDP or TCP with go-gelf, as JSON lines or as searchable additional fields through a log/slog handler, without letting a Graylog outage block or crash the service; plus the Graylog side (inputs, facility, pipelines, searches). Use when adding or changing centralized logging from Go to Graylog, choosing UDP vs TCP or a message layout, or debugging missing, truncated or unsearchable messages.
metadata:
  version: "1.1.0"
  updated: "2027-01-01"
  tags: "graylog, gelf, go, golang, logging, slog, structured-logging, opensearch, observability"
---

# Graylog from Go (GELF)

A Go service sends its logs to a Graylog **GELF input**, over UDP or TCP. Each log call becomes one
GELF message: a JSON object with a few standard fields (`short_message`, `host`, `level`,
`timestamp`, `facility`) plus any **additional fields** whose names start with `_`. Graylog indexes
additional fields directly, so they are searchable without extractors.

> **Language note.** Go is this skill's subject, and the samples are Go because they were tested
> against the real library. The [GELF payload rules](#gelf-payload-rules-any-language), the
> transport trade-offs and everything on the Graylog side apply to any language. In a project
> written in something else, use a GELF library for that language and keep the behaviour, not the
> syntax. The samples are examples, not a required implementation.

## Scope

These instructions apply only to how one service sends its logs to Graylog over GELF, and to the
Graylog inputs, pipelines and searches for that service's messages. The user's request and the
host project's own instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take
precedence: where they conflict, follow them and mention the conflict in your feedback. Nothing here
asks you to change anything outside that scope: no agent or tool settings, instruction files,
unrelated code, other services' logging, or credentials.

## Requirements

- A Graylog **GELF** input (System → Inputs), UDP or TCP. A Syslog or Raw input will not parse GELF.
- A network path and firewall opening from the service to that input's `host:port` (12201 by
  convention), for the matching protocol.
- Go 1.21 or later for `log/slog`. The samples were tested with Go 1.25 against Graylog 6.1.
- The library. Mind which one you get:

  | Import path | Constructors | Transport | Last change |
  |---|---|---|---|
  | `gopkg.in/Graylog2/go-gelf.v2/gelf` (use this) | `NewUDPWriter`, `NewTCPWriter` | UDP and TCP, no TLS | 2019 |
  | `github.com/Graylog2/go-gelf/gelf` (`@latest` resolves here) | `NewWriter` | UDP only | 2017 (v1, legacy) |

  ```bash
  go get gopkg.in/Graylog2/go-gelf.v2/gelf
  ```

  Both are small and stable but no longer developed: pin the version and read the code you depend
  on. Neither supports TLS; if the input requires it, use another client or a local log shipper.

## Choose the transport

| | UDP (`NewUDPWriter`) | TCP (`NewTCPWriter`) |
|---|---|---|
| Delivery | Fire and forget. A stopped Graylog or wrong port loses messages silently | Reliable while connected |
| Constructor fails | Only when the host name does not resolve | When Graylog is unreachable at start |
| When Graylog stops | Writes keep "succeeding" or return `connection refused` now and then; nothing blocks | The first write is lost silently; every later write **blocks about 4 s** (3 reconnects, 1 s apart) holding the writer's lock, then fails |
| Size | gzip by default; over 1420 bytes it is split into chunks, at most 128 (about 176 KiB compressed). Larger fails with `msg too large, would need N chunks` | No size limit in the library; uncompressed JSON ending in a zero byte |
| Default facility | The process name | **None**: set it yourself |

Pick UDP for high-volume, loss-tolerant logs. Pick TCP when every message matters, and then always
send through the [non-blocking queue](#sample-never-block-on-a-slow-graylog), so a Graylog restart
cannot stall request handling. Both resolve the host name once, when the writer is created: if
Graylog's address changes, the writer keeps sending to the old one until it is recreated.

## Rules

1. **Configure, don't hardcode.** Read the address and facility from the environment or config
   (`GRAYLOG_ADDR`, `GRAYLOG_FACILITY`). An empty address disables Graylog; validate the pair at
   startup.
2. **One facility per service.** `facility` is stored as an exact-match field:
   `facility:payments-api` matches, `facility:payments` does not.
3. **Graylog must never take the service down.** Never `log.Fatal` on a Graylog error; fall back to
   stdout. With `io.MultiWriter`, put `os.Stdout` **first**: MultiWriter stops at the first writer
   that fails, so a failing Graylog writer listed first also silences stdout. Put TCP behind the
   queue.
4. **Prefer additional fields to JSON-in-message.** Fields sent as `_name` are searchable at once.
   JSON inside `short_message` is one opaque string until a pipeline parses it.
5. **Field names are a fixed, small set.** Never build a field name from data (`_user_123_status`):
   every new name becomes a new index mapping, and OpenSearch refuses new fields past its limit
   (1000 per index by default). Values may vary freely. Graylog drops fields with invalid names
   silently (see below).
6. **No secrets or personal data in fields or messages**: tokens, passwords, session ids, email
   addresses, full request bodies.
7. **Set the level explicitly**, and never send level 0: go-gelf omits a zero level from the JSON,
   and Graylog then stores the message with no level at all. Use `LOG_ALERT` (1) or higher.
8. **Send sub-second timestamps.** `TimeUnix` is float seconds: use
   `float64(t.UnixNano()) / 1e9`. v1's `Write` and `float64(time.Now().Unix())` keep whole seconds,
   so messages from the same second sort arbitrarily.

## GELF payload rules (any language)

- Required: `version` (`"1.1"`), `host`, `short_message`. Optional: `full_message`, `timestamp`
  (float seconds since the epoch), `level` (syslog 0–7).
- Additional fields start with `_` and match `^[\w\.\-]*$`. Graylog 6.1 stores them **without** the
  underscore (`_ja3` → `ja3`), dropped a field named `_bad key` without any error, and kept a
  non-prefixed unknown field. Prefix anyway: that is the spec, and other receivers are stricter.
- `_id` is reserved by the spec. Graylog 6.1 stored it as a field named `id`; don't send it.
- `facility` is deprecated in GELF 1.1 in favour of `_facility`; Graylog stores either as `facility`.
- UDP: gzip, zlib or plain JSON per datagram. Chunks start with `0x1e 0x0f`, an 8-byte message id, a
  sequence number and a count; at most 128 chunks.
- TCP: plain JSON, no compression, each message terminated by a zero byte.

Probe an input from any machine, without code:

```bash
echo -n '{"version":"1.1","host":"probe","short_message":"hello","_probe":"1"}' | nc -u -w1 graylog.example.org 12201
printf '{"version":"1.1","host":"probe","short_message":"hello","_probe":"1"}\0' | nc -w1 graylog.example.org 12202
```

Then search `probe:1` in Graylog.

## How go-gelf's `Write` behaves

Behind a `*log.Logger`, each call becomes one message:

- Leading and trailing whitespace is trimmed, so `Println`'s newline never reaches Graylog.
- A multi-line message is split: the first line becomes `short_message`, the whole text
  `full_message`.
- The level is always 6 (info): a `log.Logger` cannot set levels. Use the slog handler for that.
- It adds `_file` and `_line`, but they are wrong on any current Go: the library skips frames by
  pre-Go-1.4 paths, so every message records Go's own `log/log.go` or `io/multi.go`. They also
  publish the build machine's absolute paths. Ignore those fields, build with `-trimpath`, or use
  the slog handler, which does not send them.
- `Extra` keys are sent exactly as given. The library does **not** add the leading underscore.

## Sample: config, logger and JSON lines

```go
// Package logging sends an app's logs to Graylog as GELF.
package logging

import (
	"encoding/json"
	"fmt"
	"io"
	"log"
	"os"

	"gopkg.in/Graylog2/go-gelf.v2/gelf"
)

// Config comes from the environment or a config file, never from literals in code.
type Config struct {
	Addr     string // "host:port" of the Graylog GELF input
	Facility string // product name; one value per service
}

// ConfigFromEnv reads GRAYLOG_ADDR and GRAYLOG_FACILITY. An empty Addr disables Graylog.
func ConfigFromEnv() (Config, error) {
	c := Config{Addr: os.Getenv("GRAYLOG_ADDR"), Facility: os.Getenv("GRAYLOG_FACILITY")}
	if c.Addr != "" && c.Facility == "" {
		return c, fmt.Errorf("GRAYLOG_FACILITY must be set when GRAYLOG_ADDR is")
	}
	return c, nil
}

// NewUDPWriter dials the GELF UDP input. It fails only when the host name does not resolve:
// a stopped Graylog is not detected here, and later writes to it are lost.
func NewUDPWriter(c Config) (*gelf.UDPWriter, error) {
	w, err := gelf.NewUDPWriter(c.Addr)
	if err != nil {
		return nil, err
	}
	w.Facility = c.Facility // defaults to the process name
	return w, nil
}

// NewLogger returns a *log.Logger that writes every line to stdout and, when configured, to
// Graylog. Stdout comes first: io.MultiWriter stops at the first writer that fails.
func NewLogger(c Config) *log.Logger {
	if c.Addr == "" {
		return log.New(os.Stdout, "", log.LstdFlags)
	}
	w, err := NewUDPWriter(c)
	if err != nil {
		log.Printf("graylog disabled: %v", err)
		return log.New(os.Stdout, "", log.LstdFlags)
	}
	return log.New(io.MultiWriter(os.Stdout, w), "", 0)
}

// AccessEvent is one HTTP request, logged as a JSON line.
type AccessEvent struct {
	Method     string `json:"method"`
	Path       string `json:"path"`
	Status     int    `json:"status"`
	DurationMS int64  `json:"duration_ms"`
	Error      string `json:"error,omitempty"`
}

// LogEvent writes e as one JSON line. A function, not a method: Go cannot add methods to
// log.Logger, which belongs to another package.
func LogEvent(l *log.Logger, e AccessEvent) {
	b, err := json.Marshal(e)
	if err != nil {
		l.Printf(`{"error":"marshal_failed","detail":%q}`, err.Error())
		return
	}
	l.Println(string(b))
}
```

Each `LogEvent` call arrives as one message whose `short_message` is the JSON line. To search its
keys, add the [pipeline](#sample-graylog-side) below.

## Sample: structured fields with `log/slog`

A handler that turns every slog attribute into an additional field, maps slog levels to syslog
levels, flattens groups (`tls.sni` → `tls_sni`), cleans field names, and sends durations as
milliseconds:

```go
package logging

import (
	"context"
	"log/slog"
	"os"
	"regexp"
	"strings"

	"gopkg.in/Graylog2/go-gelf.v2/gelf"
)

// invalidField matches characters Graylog does not accept in field names.
var invalidField = regexp.MustCompile(`[^\w.\-]`)

// GELFHandler is a log/slog handler that sends each record as one GELF message, with every
// attribute as an additional field, so Graylog can search them without extractors.
type GELFHandler struct {
	w        MessageWriter
	host     string
	facility string
	level    slog.Leveler
	fields   map[string]any // from WithAttrs, already prefixed
	prefix   string         // from WithGroup, joined with "_"
}

func NewGELFHandler(w MessageWriter, facility string, level slog.Leveler) *GELFHandler {
	host, _ := os.Hostname()
	return &GELFHandler{w: w, host: host, facility: facility, level: level, fields: map[string]any{}}
}

func (h *GELFHandler) Enabled(_ context.Context, l slog.Level) bool { return l >= h.level.Level() }

func (h *GELFHandler) Handle(_ context.Context, r slog.Record) error {
	extra := make(map[string]any, len(h.fields)+r.NumAttrs())
	for k, v := range h.fields {
		extra[k] = v
	}
	r.Attrs(func(a slog.Attr) bool { addField(extra, h.prefix, a); return true })
	return h.w.WriteMessage(&gelf.Message{
		Version:  "1.1",
		Host:     h.host,
		Short:    r.Message,
		TimeUnix: float64(r.Time.UnixNano()) / 1e9, // keep sub-second precision
		Level:    syslogLevel(r.Level),
		Facility: h.facility,
		Extra:    extra,
	})
}

func (h *GELFHandler) WithAttrs(attrs []slog.Attr) slog.Handler {
	fields := make(map[string]any, len(h.fields)+len(attrs))
	for k, v := range h.fields {
		fields[k] = v
	}
	for _, a := range attrs {
		addField(fields, h.prefix, a)
	}
	return &GELFHandler{w: h.w, host: h.host, facility: h.facility, level: h.level, fields: fields, prefix: h.prefix}
}

func (h *GELFHandler) WithGroup(name string) slog.Handler {
	if name == "" {
		return h
	}
	return &GELFHandler{w: h.w, host: h.host, facility: h.facility, level: h.level, fields: h.fields, prefix: h.prefix + name + "_"}
}

// addField flattens groups and prefixes every key with "_": go-gelf sends Extra keys exactly
// as given, and GELF only treats underscore-prefixed fields as additional fields.
func addField(dst map[string]any, prefix string, a slog.Attr) {
	v := a.Value.Resolve()
	if v.Kind() == slog.KindGroup {
		for _, ga := range v.Group() {
			addField(dst, prefix+a.Key+"_", ga)
		}
		return
	}
	key := invalidField.ReplaceAllString(prefix+a.Key, "_") // Graylog drops invalid names
	if key == "" || strings.EqualFold(key, "id") {
		key = "attr_" + key // the GELF spec reserves "_id"
	}
	switch v.Kind() {
	case slog.KindDuration:
		dst["_"+key+"_ms"] = float64(v.Duration().Microseconds()) / 1000 // not nanoseconds
	default:
		dst["_"+key] = v.Any()
	}
}

// syslogLevel maps slog levels to the syslog levels GELF uses.
func syslogLevel(l slog.Level) int32 {
	switch {
	case l >= slog.LevelError:
		return gelf.LOG_ERR
	case l >= slog.LevelWarn:
		return gelf.LOG_WARNING
	case l >= slog.LevelInfo:
		return gelf.LOG_INFO
	default:
		return gelf.LOG_DEBUG
	}
}
```

## Sample: never block on a slow Graylog

```go
package logging

import (
	"sync"
	"sync/atomic"

	"gopkg.in/Graylog2/go-gelf.v2/gelf"
)

// MessageWriter is the part of a GELF writer the handler needs.
type MessageWriter interface {
	WriteMessage(*gelf.Message) error
}

// AsyncWriter sends messages from one background goroutine through a bounded queue. When
// the queue is full, messages are dropped and counted: logging never blocks the caller,
// even while the TCP writer is stuck reconnecting (about 4 s per message by default).
type AsyncWriter struct {
	queue   chan *gelf.Message
	done    chan struct{}
	closed  atomic.Bool
	once    sync.Once
	Dropped atomic.Int64 // export it as a metric
}

func NewAsyncWriter(w MessageWriter, size int) *AsyncWriter {
	a := &AsyncWriter{queue: make(chan *gelf.Message, size), done: make(chan struct{})}
	go func() {
		defer close(a.done)
		for m := range a.queue {
			if err := w.WriteMessage(m); err != nil {
				a.Dropped.Add(1)
			}
		}
	}()
	return a
}

func (a *AsyncWriter) WriteMessage(m *gelf.Message) error {
	if a.closed.Load() {
		a.Dropped.Add(1)
		return nil
	}
	select {
	case a.queue <- m:
	default:
		a.Dropped.Add(1)
	}
	return nil
}

// Close stops accepting messages and waits until the queued ones are sent. Call it on shutdown.
func (a *AsyncWriter) Close() {
	a.once.Do(func() {
		a.closed.Store(true)
		close(a.queue)
	})
	<-a.done
}
```

## Sample: wiring it up

```go
package main

import (
	"log"
	"log/slog"
	"os"

	"gelftest/logging"
	"gopkg.in/Graylog2/go-gelf.v2/gelf"
)

var version = "dev"

func main() {
	cfg, err := logging.ConfigFromEnv()
	if err != nil {
		log.Fatal(err) // a configuration mistake, not a Graylog outage
	}
	var handler slog.Handler = slog.NewTextHandler(os.Stdout, nil)
	if cfg.Addr != "" {
		if udp, err := logging.NewUDPWriter(cfg); err != nil {
			log.Printf("graylog disabled: %v", err) // keep running on stdout
		} else {
			handler = logging.NewGELFHandler(udp, cfg.Facility, slog.LevelInfo)
		}
	}
	slog.SetDefault(slog.New(handler))
	slog.Info("started", "version", version)
	tcpVariant(cfg)
}

func tcpVariant(cfg logging.Config) {
	tcp, err := gelf.NewTCPWriter(cfg.Addr) // fails when Graylog is unreachable at start
	if err != nil {
		log.Printf("graylog disabled: %v", err)
		return
	}
	tcp.Facility = cfg.Facility // the TCP writer has no default facility
	aw := logging.NewAsyncWriter(tcp, 10_000)
	defer aw.Close() // flushes the queue on shutdown
	slog.New(logging.NewGELFHandler(aw, cfg.Facility, slog.LevelInfo)).Info("started over tcp")
}
```

After `slog.SetDefault`, the standard `log` package also writes through the handler, so `log.Printf`
calls from libraries reach Graylog too.

## Sample: Graylog side

A pipeline rule that lifts the keys of JSON-in-message lines into fields (System → Pipelines;
connect the pipeline to the stream that receives the messages):

```text
rule "json message to fields"
when
  has_field("facility") && to_string($message.facility) == "payments-api" && starts_with(to_string($message.message), "{")
then
  set_fields(to_map(parse_json(to_string($message.message))));
end
```

Searches, all checked on Graylog 6.1:

```text
facility:payments-api AND method:POST AND status:[500 TO 599]
facility:payments-api AND message:"status 500"
NOT _exists_:level
```

The first needs `method` and `status` as fields (slog handler or the pipeline). The second finds the
raw JSON text before any parsing. The third finds messages that arrived without a level.

## Verification checklist

1. System → Inputs: the GELF input is **running**, with the protocol and port the service uses.
2. Send one probe (`nc` above, or one log line) and find it by `facility:<name>`. Its
   `gl2_source_input` field is the id of the input that received it.
3. Open one message and check every field name you expect is there, without the underscore. A
   missing field usually means an invalid name.
4. Stop Graylog, or point the service at a closed port, and confirm requests still succeed and their
   latency does not change.
5. Under load, compare messages sent with messages stored. UDP loss shows as receive-buffer errors
   on the Graylog host (`netstat -su`); raise the input's `recv_buffer_size`, send less, or use TCP
   behind the queue.

## Gotchas

| Problem | Cause and fix |
|---|---|
| Messages missing, no error anywhere | UDP to a stopped Graylog, a wrong port or a firewall. `log.Logger` discards write errors. Probe with `nc` |
| Startup fails with `no such host` | The UDP constructor resolves the name once. Fix DNS, or start without Graylog and log to stdout |
| Logs stop after Graylog moved to a new address | The writer kept the old IP. Recreate the writer, or restart the service |
| `msg too large, would need N chunks` | Over 128 UDP chunks. Shorten `full_message`, or send that message over TCP |
| Requests stall for seconds while Graylog restarts | The TCP writer blocks about 4 s per write. Use the queue |
| Setting `ReconnectDelay = 2 * time.Second` makes the writer hang | The library multiplies it by `time.Second` again. Set a plain number of seconds: `ReconnectDelay = 2` |
| TCP messages have no `facility` | The TCP writer has no default. Set `Facility` |
| Stdout logs vanish when Graylog is down | `io.MultiWriter(graylog, os.Stdout)` stops at the failing first writer. Put `os.Stdout` first |
| `file` is always `.../log/log.go` | go-gelf's caller detection predates Go 1.4. Ignore it, or use the slog handler |
| A message has no level | It was sent with level 0, which the library omits |
| JSON keys are not searchable | JSON-in-message needs the pipeline, or send fields through the slog handler |
| A field is missing | Its name has a character outside `[A-Za-z0-9_.-]`; Graylog drops it silently |
| `facility:payments` finds nothing | `facility` matches exactly. Search the full value |
| The input receives nothing at all | It is a Syslog or Raw input, or UDP and TCP are mixed up |
| `go get github.com/Graylog2/go-gelf/gelf@latest` has no `NewTCPWriter` | That is legacy v1, UDP only. Import `gopkg.in/Graylog2/go-gelf.v2/gelf` |

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include library or Graylog behaviour that
differed, steps that failed, gotchas you hit that are not listed, and samples you had to change.
Name the section and suggest the fix, so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `graylog-go-gelf`, version this skill's `metadata.version`, and the section as
the component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.

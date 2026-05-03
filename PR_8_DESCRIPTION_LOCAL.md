### What problem does this PR solve?

Issue Number: close #8

Problem Summary:
`perflock` fails to build on macOS because `cmd/perflock/creds.go` uses Linux-only `syscall` symbols (`syscall.Ucred`, `syscall.UnixCredentials`, `syscall.SO_PASSCRED`, `syscall.ParseUnixCredentials`) that do not exist on Darwin.

### What changed and how does it work?
- Replace direct `syscall` usage with the `inet.af/peercred` package, which abstracts peer credential retrieval across Linux, macOS, and other Unix-like systems.
- This allows `perflock` to compile and run on macOS (tested on Monterey 12.0.1 / darwin/amd64) while keeping existing Linux behavior intact.

### Check List

Tests
- [x] Unit test — existing integration-style tests continue to pass on Linux.
- [ ] Integration test
- [x] Manual test (add detailed scripts or steps below)
- [ ] No need to test

Manual test steps:
1. On macOS (darwin/amd64) with Go 1.17+:
   - `git clone https://github.com/aclements/perflock`
   - `cd perflock`
   - `go build ./cmd/perflock`
2. Verify the binary compiles without `undefined: syscall.Ucred` errors.
3. On Linux, verify:
   - `go test ./...` passes.
   - `sudo ./install.bash` still starts the perflock daemon correctly.

Side effects
- [ ] Performance regression: Consumes more CPU
- [ ] Performance regression: Consumes more Memory
- [ ] Breaking backward compatibility

Documentation
- [ ] Affects user behaviors
- [ ] Contains syntax changes
- [ ] Contains variable changes
- [ ] Contains experimental features
- [ ] Changes MySQL compatibility

### Release note

```release-note
Fix macOS build failure by using inet.af/peercred to abstract peer-credential syscalls.
```

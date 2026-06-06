# Security Policy

## Reporting a Vulnerability

Use GitHub's Security Advisories feature to report security concerns
privately.

Expect a response within 7 days. If the issue is confirmed, a fix
will be released as a patch version.

## Scope

fsm is a small C++ finite state machine library with no network stack
and no external dependencies. The primary attack surface is out-of-bounds
access in state/transition tables and use-after-free in callbacks.

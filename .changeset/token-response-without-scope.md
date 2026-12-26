---
'@modelcontextprotocol/client': patch
---

When a token response has no `scope`, the client now saves the requested scope with the tokens (RFC 6749 §5.1), so a later scope step-up asks for it again instead of dropping it. For a sign-in the requested scope is kept in the new optional `OAuthDiscoveryState.requestedScope`, so `saveDiscoveryState()` is now also called before a redirect that asks for another scope than the saved state names.

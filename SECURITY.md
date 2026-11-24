# Security policy

Report a vulnerability privately via GitHub, not in a public issue.

## Supported versions

Only the latest release gets security fixes.

## Report a vulnerability

Use [GitHub private vulnerability reporting](https://github.com/hoeze-org/ansible-collection-hardening/security/advisories/new).
Only the maintainers can read the report. Do not open a public issue or pull
request for it.

Examples of a vulnerability: a role leaves an algorithm enabled that its
policy excludes, or a failed run leaves a service in an insecure state.

Include the role, the collection version, the target system and the steps to
reproduce. Remove host names, IP addresses, user names and keys from all
output.

The maintainers develop the fix in the private advisory. They publish the
advisory together with the release that contains the fix.

## Why

Contributors to HelloWorld need the reviewed Causeway OpenSpec workflow in a standalone clone.
Step 4b of [CAUSEWAY-4088](https://issues.apache.org/jira/browse/CAUSEWAY-4088) brings it to the development branch without requiring a global skills installation.

## What Changes

- Adopt the shared skills, notices, standards and revision lock on `v4-jpa-SNAPSHOT`.
- Document local checks for JDK 21 and the single-module Wicket application.
- Verify discovery and repeat synchronisation independently of the other applications.

## Capabilities

### New Capabilities

- `helloworld-agent-skills` covers standalone discovery and repository-owned guidance.

### Modified Capabilities

None.

## Impact

Keep the application, build, release tags and other branches untouched.
OpenSpec use remains optional.

---
name: gws-docs
version: 1.0.0
description: "Google Docs: Create, read, and edit documents programmatically."
metadata:
  workspace: business
  extensionKind: integration
  openclaw:
    category: productivity
    requires:
      bins:
        - gws
    install:
      - kind: npm
        package: "@googleworkspace/cli"
        bins:
          - gws
  agent:
    triggers:
      - "google docs"
      - "document"
---

# Google Docs (gws docs)

Manage Google Docs using the `gws docs` command.

## Prerequisites

Install and authenticate the gws CLI first (see **[gws](/skills/gws)** skill).

## Document Operations

```bash
# Note: gws docs uses Drive API for creation, then documents API for editing

# Create document (via Drive)
gws drive files create --json '{
  "name": "Meeting Notes",
  "mimeType": "application/vnd.google-apps.document"
}'

# Get document content
gws docs documents get --params '{"documentId": "DOCUMENT_ID"}'

# List your documents
gws drive files list --params '{"q": "mimeType='application/vnd.google-apps.document'"}'
```

## Tips

- Docs are created via Drive API (`mimeType: application/vnd.google-apps.document`)
- Use the returned `documentId` with `gws docs documents get` to retrieve content
- For full editing, use Google Docs API directly with the document ID

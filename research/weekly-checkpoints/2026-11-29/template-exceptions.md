# Template coverage exception

- [#23427](https://n8n.io/workflows/23427/) remains open. The official detail endpoint returned HTTP 404 on collection and retry. The public page returned HTTP 200 and contains the matching title, but the page response did not expose the workflow connections.
- Coverage at this check: 439 of 440 have structural records. Keep #23427 in the denominator. Recheck the official detail or an official downloadable workflow before marking the record as structurally reviewed.
- Alternate official checks: the detail endpoint without the `/api` prefix and the public product description endpoint both returned HTTP 404.

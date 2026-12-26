# Terraform construct audit: `example_widget`

Status: FAIL
Diff: aabbccdd
Round: 1

## Findings

| ID | Route | Severity | Problem | Evidence | Required change |
| --- | --- | --- | --- | --- | --- |
| A001 | PORT_GAP | high | Update ignores size changes. | `widget.go:70` | Send size when it changes. |
| A002 | PORT_GAP | high | Server-side apply defaults to field manager `terraform`. | `apply.go:32` | Use the Unobin identity and test the request. |

## Confirmed behavior

- Create and read satisfy the spec.

## Coverage

- Terraform remnants: FOUND
- Checked target paths and contents and traced the default field manager to the apply request.
- The update test does not assert the request.

## Remaining delta

- Fix A001 and A002 and test both requests.

# Contributing to FlipNotes

Thanks for helping improve FlipNotes. Please work with the existing application architecture and connector boundaries; do not replace the app with a new implementation.

## Before starting
- Open an issue describing the problem or proposed feature.
- Identify which marketplace connector and API capability are involved.
- Distinguish verified live marketplace data, user-provided imports and illustrative demo records.
- Never invent reviews, ratings, publisher details or integration status.
- Do not include real user data, credentials, API tokens or private marketplace exports in issues or pull requests.

## Development
- Use Bun 1.x and install with `bun install --frozen-lockfile`.
- Run `bun run lint`, `bun test` and `bun run build`.
- Preserve the current connector interface and report unavailable sources honestly.
- Verify API access requirements, ownership restrictions, rate limits and provider terms before implementing a connector.
- Keep secrets server-side and preserve TLS certificate verification.

## Pull requests
Describe the connector, endpoints and data types changed; explain how you tested it; state any provider access or account prerequisites. Include tests and update documentation when behavior or configuration changes.

## Data and privacy
Use synthetic or explicitly authorised datasets. Do not upload customer reviews or personal data without a lawful basis and permission.

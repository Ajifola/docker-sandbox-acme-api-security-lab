# Docker Sandbox API Security Lab

A practical Docker Sandbox Kit project demonstrating network restrictions and proxy-managed API credentials.

## Project Overview

This lab uses HTTPBin as a public test API to demonstrate three security capabilities:

- **Network policy:** Restricts outbound access to approved hosts, HTTP methods, and paths.
- **Credential management:** Uses proxy-managed credentials instead of exposing the actual API token directly to the agent.
- **Agent context:** Provides instructions to the agent on how to use the test API safely.

## Security Configuration

The sandbox configuration allows:

- Host: `httpbin.org`
- Methods: `GET` and `HEAD`
- Path: `/bearer`
- Authentication header: `Authorization: Bearer`

Other requests, including POST requests, are denied by the configured network policy.

## Technologies Used

- Docker Desktop
- Docker Sandbox
- Docker Sandbox Kit
- PowerShell
- YAML
- HTTPBin

## Tests Performed

| Test | Result |
|---|---|
| Request to an unapproved website | Blocked |
| GET request to `/bearer` | Allowed |
| POST request to `/bearer` | Blocked |
| Bearer authentication test | Successful |

## Security Notes

- HTTPBin is used for testing, not a production Acme API.
- Never commit real API credentials to this repository.
- Credentials are managed by the sandbox proxy.

## Learning Objectives

1. Configuring Docker Sandbox capabilities.
2. Applying outbound network restrictions.
3. Understanding proxy-managed credentials.
4. Testing HTTP methods and access policies.
5. Building and inspecting a Docker Sandbox Kit.

## Author

GitHub: https://github.com/ajifola007

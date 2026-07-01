# API Contract Specification

## Purpose

本规范定义项目对外 HTTP API 的统一契约与校验规则，作为所有接口变更的基线约束与评审依据。任何新增或修改的端点都必须满足这里的约定，以保证一致性与可演进性。

## Requirements

### Requirement: Versioned base path

The system SHALL expose HTTP APIs under a versioned base path.

#### Scenario: Default versioning

- **WHEN** an endpoint is introduced or modified
- **THEN** it SHALL be served under a stable version prefix (for example: /api/v1)
- **AND** breaking changes SHALL require a new version prefix

### Requirement: JSON naming and time format

The system SHALL standardize JSON field naming and timestamp formats across all endpoints.

#### Scenario: Field and time conventions

- **WHEN** a request or response body contains JSON fields
- **THEN** field names SHALL use lowerCamelCase
- **AND** timestamps SHALL use ISO 8601 with timezone (for example: 2026-05-06T12:34:56Z)

### Requirement: Consistent error model

The system SHALL return errors in a consistent, machine-readable structure.

#### Scenario: Returning an application error

- **WHEN** the API rejects a request due to client error
- **THEN** it SHALL return a non-2xx HTTP status
- **AND** the response body SHALL include code, message, and details
- **AND** the response body SHALL be stable for programmatic handling

### Requirement: Input validation reporting

The system SHALL report input validation failures in a consistent way.

#### Scenario: Invalid request payload

- **WHEN** the request body or query params fail validation
- **THEN** the API SHALL return HTTP 400
- **AND** the response SHALL include which fields are invalid and why

### Requirement: Pagination for collections

The system SHALL paginate collection responses using a consistent strategy.

#### Scenario: Listing resources

- **WHEN** an endpoint returns a collection of resources
- **THEN** it SHALL use cursor-based pagination by default
- **AND** it SHALL return nextCursor when more results exist

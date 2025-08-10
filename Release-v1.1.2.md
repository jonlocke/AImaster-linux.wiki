## [v1.1.2] - 2025-08-10
### Changed
- **Endpoint handling refactor**:
  - Removed duplicate `startup_derive_tags_endpoint` and `derive_tags_endpoint` functions from `src/main.cpp`.
  - Added new header `include/endpoint_utils.hpp` providing a centralized `EndpointResolver` utility.
  - Consolidated all endpoint derivations to `EndpointResolver::deriveTagsEndpoint(...)`, `chatEndpoint(...)`, and `embedEndpoint(...)`.
  - Fixed lingering reference in `check_ollama_connectivity()` to prevent compilation failure.
- Codebase now uses a single source of truth for API endpoint paths, improving maintainability and reducing redundancy.

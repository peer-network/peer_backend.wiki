## 1.6.0 → 1.7.0

# 🚀 Features

* **Multipart Post Creation**:

  * Support for JPEG/PNG/OGG/Audio MIME uploads.
  * Automatic file type detection and validation.
  * File size and upload count limits.
  * New SQL table for file uploads.
* **Eligibility & Token**:

  * New table for eligibility token expiry.
  * New token transfer flow (v1 + v2).
  * Database transactions with commit/rollback support.
  * Token expiry logic across multiple stages.
* **Guest API**:

  * Guest Post API for non-registered users.
  * Guest ListPosts endpoint.

# 🐛 Bug Fixes

* **Media Handling**:

  * Corrected swapped width/height in images (EXIF 6/8) and videos (rotation 90/270).
  * Removed deprecated WebM support.
* **Code Quality**:

  * Resolved all PHPStan issues (levels 1–5).
  * Fixed WalletMapper and schema builder bugs.
  * Cleaned up temporary multipart/PhpStan files.
* **Post**:

  * Removed obsolete deletePost API functions.
  * Fixed post URL in responses.
  * Fixed guest schema (referralUuid no longer required).
* **CI**:

  * Fixed Newman error 403.
  * Corrected Makefile typos.
* **General**:

  * Fixed GraphQL schema issues.
  * Fixed SQL migration problems.

# ♻️ Changes & Improvements

* **Mint Logic**:

  * Refactored mint (alpha + defect).
  * Logic extracted into dedicated service.
  * Improved commit/transaction handling.
* **Response Codes**: Unified codes across Posts, Comments, Transfers, Files.
* **Validation**:

  * Fixed media length checks.
  * Increased upload limits (up to 100).
  * Excluded empty media uploads.
* **User Search**: Enhanced search by username + slug.
* **Filters**: New filter & validator functions introduced.

# ⚡ Performance & Infrastructure

* Optimized database queries in mappers.
* Enhanced Makefile (db, logs, bash-backend tasks).
* Updated Dockerfiles (FFI, Newman parent image).
* Improved local setup (README\_local\_ci).
* Added new integration test seeds.
* Rust/FFI support added.
* Winlogs + wallet logging.

# 🗄️ Database & Migrations

* `20250729000000_eligibility_token_expires_table.sql` (token expiry).
* New upload SQL table.
* DB transactions with rollback/commit.
* Updated test seeds.

# 🧪 CI & Testing

* Updated `Newman_backend_test.yaml`.
* Added `jq` integration in CI pipeline.
* Postman collections fully automated in CI.
* Automatic validation for media resolution.
* Tests for token transfer, eligibility expiry, and guest endpoints.

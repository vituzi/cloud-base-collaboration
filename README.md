# cloud-base-collaboration
# main.py

“””
FastAPI application entry point.
Registers global validation/sanitization exception handlers
and mounts all routers.
“””

from fastapi import FastAPI
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException

from validation.middleware import http_exception_handler, validation_exception_handler
from routes.auth import router as auth_router
from routes.documents import router as documents_router

app = FastAPI(
title=“Cloud Document Collaboration Platform”,
version=“1.0.0”,
docs_url=”/docs”,
)

# ── Register global exception handlers ────────────────────────────────────────

app.add_exception_handler(RequestValidationError, validation_exception_handler)
app.add_exception_handler(HTTPException, http_exception_handler)

# ── Mount routers ──────────────────────────────────────────────────────────────

app.include_router(auth_router)
app.include_router(documents_router)

# ── Health check ───────────────────────────────────────────────────────────────

@app.get(”/health”, include_in_schema=False)
async def health():
return {“status”: “ok”}


# validation/schemas.py

“””
Pydantic v2 schemas for the Cloud Document Collaboration Platform.
Covers: Auth, Documents, Collaboration Ops, Search, Sharing.

Rules enforced per field:

- Type checking (Pydantic native)
- Length limits (min_length / max_length / max_items)
- Pattern / regex constraints
- Enum membership
- Unexpected fields REJECTED via model_config(extra=“forbid”)
  “””

from **future** import annotations

import re
from datetime import datetime
from enum import Enum
from typing import Annotated, Any, Optional
from uuid import UUID

from pydantic import (
BaseModel,
EmailStr,
Field,
field_validator,
model_validator,
ConfigDict,
)

# ── Constants ──────────────────────────────────────────────────────────────────

PRINTABLE_ASCII = re.compile(r”^[\x20-\x7E\n\r\t]*$”)
SAFE_SLUG       = re.compile(r”^[a-zA-Z0-9_- ]+$”)

# ── Base model: strict mode (rejects unexpected fields everywhere) ─────────────

class StrictModel(BaseModel):
model_config = ConfigDict(
extra=“forbid”,          # ← reject any field not declared
str_strip_whitespace=True,
validate_assignment=True,
populate_by_name=True,
)

# ── Shared annotated types ─────────────────────────────────────────────────────

SafeStr   = Annotated[str, Field(min_length=1, max_length=255, pattern=r”^[\x20-\x7E\n\r\t]+$”)]
ShortStr  = Annotated[str, Field(min_length=1, max_length=100,  pattern=r”^[\x20-\x7E]+$”)]
TagStr    = Annotated[str, Field(min_length=1, max_length=50,   pattern=r”^[a-zA-Z0-9_- ]+$”)]
UUIDStr   = UUID   # Pydantic validates UUID format natively

# ── Enums ──────────────────────────────────────────────────────────────────────

class Visibility(str, Enum):
private = “private”
team    = “team”
public  = “public”

class DocumentRole(str, Enum):
viewer    = “viewer”
commenter = “commenter”
editor    = “editor”

class SortBy(str, Enum):
relevance = “relevance”
created   = “created”
updated   = “updated”

class OpType(str, Enum):
insert = “insert”
delete = “delete”
retain = “retain”
format = “format”

# ════════════════════════════════════════════════════════════════════════════════

# AUTH SCHEMAS

# ════════════════════════════════════════════════════════════════════════════════

class LoginRequest(StrictModel):
email:    EmailStr = Field(…, max_length=254)
password: str      = Field(…, min_length=8, max_length=128)

```
@field_validator("email")
@classmethod
def lowercase_email(cls, v: str) -> str:
    return v.lower()
```

class RegisterRequest(StrictModel):
email:    EmailStr = Field(…, max_length=254)
password: str      = Field(…, min_length=8, max_length=128)
name:     ShortStr
timezone: Optional[str] = Field(None, max_length=64)

```
@field_validator("email")
@classmethod
def lowercase_email(cls, v: str) -> str:
    return v.lower()

@field_validator("password")
@classmethod
def password_strength(cls, v: str) -> str:
    errors = []
    if not re.search(r"[A-Z]", v):
        errors.append("at least one uppercase letter")
    if not re.search(r"[0-9]", v):
        errors.append("at least one digit")
    if not re.search(r"[^A-Za-z0-9]", v):
        errors.append("at least one special character")
    if errors:
        raise ValueError(f"Password must contain: {', '.join(errors)}")
    return v

@field_validator("timezone")
@classmethod
def valid_timezone(cls, v: Optional[str]) -> Optional[str]:
    if v is None:
        return v
    import zoneinfo
    try:
        zoneinfo.ZoneInfo(v)
    except Exception:
        raise ValueError(f"Unknown timezone: {v!r}")
    return v
```

class ResetPasswordRequest(StrictModel):
token:        str = Field(…, min_length=64, max_length=64)
new_password: str = Field(…, min_length=8, max_length=128)

```
@field_validator("new_password")
@classmethod
def password_strength(cls, v: str) -> str:
    return RegisterRequest.password_strength(v)
```

# ════════════════════════════════════════════════════════════════════════════════

# DOCUMENT SCHEMAS

# ════════════════════════════════════════════════════════════════════════════════

class CreateDocumentRequest(StrictModel):
title:       SafeStr
content:     str            = Field(””, max_length=1_000_000)
template_id: Optional[UUID] = None
tags:        list[TagStr]   = Field(default_factory=list, max_length=20)
visibility:  Visibility     = Visibility.private

```
@field_validator("content")
@classmethod
def no_null_bytes(cls, v: str) -> str:
    if "\x00" in v:
        raise ValueError("Content must not contain null bytes")
    return v
```

class UpdateDocumentRequest(StrictModel):
title:      Optional[SafeStr]    = None
content:    Optional[str]        = Field(None, max_length=1_000_000)
tags:       Optional[list[TagStr]] = Field(None, max_length=20)
visibility: Optional[Visibility] = None

```
@model_validator(mode="after")
def at_least_one_field(self) -> "UpdateDocumentRequest":
    if all(v is None for v in self.model_dump().values()):
        raise ValueError("At least one field must be provided")
    return self

@field_validator("content")
@classmethod
def no_null_bytes(cls, v: Optional[str]) -> Optional[str]:
    if v and "\x00" in v:
        raise ValueError("Content must not contain null bytes")
    return v
```

class ShareDocumentRequest(StrictModel):
user_id:    UUID
role:       DocumentRole
expires_at: Optional[datetime] = None

```
@field_validator("expires_at")
@classmethod
def expiry_in_future(cls, v: Optional[datetime]) -> Optional[datetime]:
    if v and v <= datetime.utcnow():
        raise ValueError("expires_at must be a future datetime")
    return v
```

# ════════════════════════════════════════════════════════════════════════════════

# COLLABORATIVE OPERATION SCHEMAS

# ════════════════════════════════════════════════════════════════════════════════

class Operation(StrictModel):
type:     OpType
position: int                        = Field(…, ge=0, le=10_000_000)
length:   Optional[int]              = Field(None, ge=1, le=100_000)
text:     Optional[str]              = Field(None, max_length=10_000)
attrs:    Optional[dict[str, Any]]   = None

```
@field_validator("attrs")
@classmethod
def validate_attrs(cls, v: Optional[dict]) -> Optional[dict]:
    if v is None:
        return v
    if len(v) > 20:
        raise ValueError("attrs must have at most 20 keys")
    for key, val in v.items():
        if len(key) > 32:
            raise ValueError(f"attr key '{key}' exceeds 32 characters")
        if isinstance(val, str) and len(val) > 256:
            raise ValueError(f"attr value for '{key}' exceeds 256 characters")
        if not isinstance(val, (str, bool, int, float)):
            raise ValueError(f"attr value for '{key}' must be str, bool, or number")
    return v

@model_validator(mode="after")
def validate_op_constraints(self) -> "Operation":
    if self.type == OpType.insert and not self.text:
        raise ValueError("insert operation requires 'text'")
    if self.type == OpType.delete and not self.length:
        raise ValueError("delete operation requires 'length'")
    return self
```

class BatchOperationsRequest(StrictModel):
document_id: UUID
revision:    int              = Field(…, ge=0)
ops:         list[Operation]  = Field(…, min_length=1, max_length=500)

# ════════════════════════════════════════════════════════════════════════════════

# SEARCH SCHEMA

# ════════════════════════════════════════════════════════════════════════════════

class SearchFilters(StrictModel):
visibility: Optional[Visibility]  = None
tags:       Optional[list[TagStr]] = Field(None, max_length=10)
date_from:  Optional[datetime]    = None
date_to:    Optional[datetime]    = None

```
@model_validator(mode="after")
def date_range_valid(self) -> "SearchFilters":
    if self.date_from and self.date_to and self.date_from >= self.date_to:
        raise ValueError("date_from must be before date_to")
    return self
```

class SearchRequest(StrictModel):
q:       str           = Field(…, min_length=2, max_length=200)
page:    int           = Field(1,  ge=1, le=1000)
limit:   int           = Field(20, ge=1, le=100)
sort_by: SortBy        = SortBy.relevance
filters: Optional[SearchFilters] = None

```
@field_validator("q")
@classmethod
def sanitize_query(cls, v: str) -> str:
    # Strip any SQL / NoSQL injection patterns at schema level
    forbidden = ["--", ";--", "/*", "*/", "xp_", "UNION", "SELECT", "DROP"]
    upper = v.upper()
    for token in forbidden:
        if token.upper() in upper:
            raise ValueError(f"Search query contains forbidden pattern: {token!r}")
    return v
```
# validation/sanitizer.py

“””
Multi-layer sanitization pipeline for the Cloud Document Collaboration Platform.

Applied AFTER Pydantic schema validation:

- Pydantic  → shape, types, lengths, patterns, unexpected fields
- Sanitizer → strip malicious content from string values

Dependencies:
pip install bleach nh3 markupsafe
“””

from **future** import annotations

import html
import re
import unicodedata
from typing import Any

import nh3  # Rust-backed HTML sanitizer (replaces bleach for speed + safety)

# ── Allowed HTML configuration ────────────────────────────────────────────────

ALLOWED_TAGS: set[str] = {
“p”, “br”, “strong”, “em”, “u”, “s”,
“h1”, “h2”, “h3”, “h4”,
“ul”, “ol”, “li”,
“blockquote”, “code”, “pre”,
“a”,
}

ALLOWED_ATTRIBUTES: dict[str, set[str]] = {
“a”: {“href”, “rel”, “target”},
“*”: {“class”},   # allow class on any element (for syntax highlighting)
}

# ── Compiled regex patterns ───────────────────────────────────────────────────

_MULTI_WHITESPACE  = re.compile(r”[ \t]+”)          # collapse spaces/tabs
_CONTROL_CHARS     = re.compile(r”[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]”)  # strip control chars
_ZERO_WIDTH        = re.compile(r”[\u200B-\u200D\uFEFF\u00AD]”)         # strip zero-width / soft hyphens

# ════════════════════════════════════════════════════════════════════════════════

# PUBLIC API

# ════════════════════════════════════════════════════════════════════════════════

def sanitize_html(raw: str) -> str:
“””
Sanitize rich-text HTML document content.
Strips disallowed tags, attributes, and javascript: URIs.
Forces rel=“noopener noreferrer” on all <a> tags.
“””
cleaned = nh3.clean(
raw,
tags=ALLOWED_TAGS,
attributes=ALLOWED_ATTRIBUTES,
url_schemes={“https”, “http”},   # strips javascript:, data:, etc.
link_rel=“noopener noreferrer”,  # auto-added to every <a>
strip_comments=True,
)
# Secondary: strip any remaining control characters Rust may have passed through
return _CONTROL_CHARS.sub(””, cleaned)

def sanitize_text(raw: str) -> str:
“””
Sanitize plain text fields: titles, names, tags.
- HTML-encodes special characters
- Strips control characters and zero-width chars
- Normalizes unicode to NFC
- Collapses internal whitespace
“””
# 1. Normalize unicode (NFC) — prevents homoglyph attacks
normalized = unicodedata.normalize(“NFC”, raw)

```
# 2. Strip zero-width / invisible characters
no_invisible = _ZERO_WIDTH.sub("", normalized)

# 3. Strip control characters (keep \n \r \t)
no_control = _CONTROL_CHARS.sub("", no_invisible)

# 4. HTML-encode < > & " ' so output is safe for any rendering context
encoded = html.escape(no_control, quote=True)

# 5. Collapse repeated spaces/tabs (preserve single spaces)
collapsed = _MULTI_WHITESPACE.sub(" ", encoded)

return collapsed.strip()
```

def sanitize_object(
obj: dict[str, Any],
rich_text_fields: set[str] | None = None,
) -> dict[str, Any]:
“””
Recursively sanitize all string values in a validated Pydantic dict.

```
Args:
    obj:               The validated .model_dump() output.
    rich_text_fields:  Field names that should use sanitize_html
                       instead of sanitize_text.

Returns:
    A new dict with all strings sanitized.
"""
rich = rich_text_fields or set()

def _sanitize(key: str, value: Any) -> Any:
    if isinstance(value, str):
        return sanitize_html(value) if key in rich else sanitize_text(value)
    if isinstance(value, list):
        return [_sanitize(key, item) for item in value]
    if isinstance(value, dict):
        return {k: _sanitize(k, v) for k, v in value.items()}
    return value  # int, float, bool, UUID, datetime — pass through

return {k: _sanitize(k, v) for k, v in obj.items()}
```

# ── Convenience wrappers ──────────────────────────────────────────────────────

def sanitize_document(data: dict[str, Any]) -> dict[str, Any]:
“”“Sanitize a CreateDocument or UpdateDocument payload.”””
return sanitize_object(data, rich_text_fields={“content”})

def sanitize_profile(data: dict[str, Any]) -> dict[str, Any]:
“”“Sanitize a user registration / profile update payload.”””
return sanitize_object(data, rich_text_fields=set())

def sanitize_search(data: dict[str, Any]) -> dict[str, Any]:
“”“Sanitize a search request payload.”””
return sanitize_object(data, rich_text_fields=set())

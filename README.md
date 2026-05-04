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
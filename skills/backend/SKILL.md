---
name: backend
description: "Use this skill when designing or building REST/GraphQL APIs, implementing authentication, writing middleware, or structuring backend services in Node.js, Python, Go, or Java. Trigger when the user mentions API endpoints, route handlers, JWT/OAuth, request validation, rate limiting, or server-side error handling."
---

## When to Use
- Designing REST or GraphQL API endpoints
- Implementing authentication/authorization (JWT, OAuth 2.0)
- Writing middleware, request validation, or error handling
- Setting up rate limiting, logging, or API versioning
- Structuring a backend service or microservice

## Core Concepts

### REST API Design
- Use nouns for resources (`/users`, `/orders`), not verbs (`/getUsers`)
- HTTP methods: GET (read), POST (create), PUT (replace), PATCH (update), DELETE (remove)
- Status codes: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity, 429 Too Many Requests, 500 Internal Server Error
- Version APIs via URL prefix (`/v1/users`) or header (`Accept: application/vnd.api+json;version=1`)

### Authentication Patterns
- **JWT**: Stateless, short-lived access tokens (15min) + long-lived refresh tokens (7d)
- **OAuth 2.0**: Use Authorization Code flow for server apps, PKCE for SPAs/mobile
- Store refresh tokens in httpOnly cookies, never localStorage
- Always hash passwords with bcrypt (cost factor 12+) or argon2

## Patterns & Examples

### Express.js API with Validation + Error Handling

```typescript
// middleware/validate.ts
import { z } from "zod";
import { Request, Response, NextFunction } from "express";

const validate = (schema: z.ZodSchema) =>
  (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      return res.status(422).json({
        error: "Validation failed",
        details: result.error.flatten().fieldErrors,
      });
    }
    req.body = result.data;
    next();
  };

// routes/users.ts
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2).max(100),
  role: z.enum(["admin", "user"]).default("user"),
});

router.post("/users", validate(CreateUserSchema), async (req, res, next) => {
  try {
    const user = await userService.create(req.body);
    res.status(201).json(user);
  } catch (err) {
    next(err);
  }
});
```

### Global Error Handler

```typescript
// middleware/errorHandler.ts
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: err.message,
      code: err.code,
    });
  }
  logger.error("Unhandled error", { err, path: req.path, method: req.method });
  res.status(500).json({ error: "Internal server error" });
});

class AppError extends Error {
  constructor(public message: string, public statusCode: number, public code: string) {
    super(message);
  }
}
```

### JWT Auth Middleware

```typescript
const authenticate = (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.replace("Bearer ", "");
  if (!token) return res.status(401).json({ error: "Missing token" });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET!) as TokenPayload;
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
};

const authorize = (...roles: string[]) =>
  (req: Request, res: Response, next: NextFunction) => {
    if (!roles.includes(req.user.role))
      return res.status(403).json({ error: "Insufficient permissions" });
    next();
  };

router.delete("/users/:id", authenticate, authorize("admin"), deleteUser);
```

### Rate Limiting (Express)

```typescript
import rateLimit from "express-rate-limit";

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  standardHeaders: true,
  message: { error: "Too many requests", retryAfter: "15 minutes" },
});
app.use("/api/", apiLimiter);

// Stricter limit for auth endpoints
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 5 });
app.use("/api/auth/login", authLimiter);
```

### Structured Logging

```typescript
import pino from "pino";
const logger = pino({ level: process.env.LOG_LEVEL || "info" });

// Request logging middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on("finish", () => {
    logger.info({
      method: req.method,
      path: req.path,
      status: res.statusCode,
      duration: Date.now() - start,
      userAgent: req.headers["user-agent"],
    });
  });
  next();
});
```

### Python FastAPI Equivalent

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, EmailStr

class CreateUser(BaseModel):
    email: EmailStr
    name: str
    role: str = "user"

@app.post("/users", status_code=201)
async def create_user(user: CreateUser, db: Session = Depends(get_db)):
    if await db.execute(select(User).where(User.email == user.email)).scalar():
        raise HTTPException(409, "Email already registered")
    new_user = User(**user.model_dump())
    db.add(new_user)
    await db.commit()
    return new_user
```

## Common Mistakes
- Returning 200 for everything — use correct status codes
- Leaking stack traces in production error responses
- Not validating request bodies (trusting client input)
- Storing JWTs in localStorage (XSS vulnerable) — use httpOnly cookies
- No rate limiting on auth endpoints (brute force risk)
- Logging sensitive data (passwords, tokens, PII)
- Inconsistent error response formats across endpoints
- Not setting CORS properly — overly permissive `*` in production

## Quick Reference

```bash
# Project scaffold (Node/TS)
mkdir -p src/{routes,middleware,services,models,utils}
npm i express zod pino jsonwebtoken bcrypt express-rate-limit cors helmet
npm i -D typescript @types/express @types/node tsx

# FastAPI scaffold
pip install fastapi uvicorn pydantic sqlalchemy python-jose passlib
uvicorn app.main:app --reload --port 8000

# Common HTTP status codes
# 200 OK          201 Created      204 No Content
# 400 Bad Request 401 Unauthorized 403 Forbidden
# 404 Not Found   409 Conflict     422 Unprocessable
# 429 Rate Limited 500 Server Error
```

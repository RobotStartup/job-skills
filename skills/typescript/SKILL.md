---
name: typescript
description: "Use this skill when writing or reviewing TypeScript code for frontend or backend. Trigger when the user mentions TypeScript types, generics, utility types, Zod validation, tsconfig settings, typing API responses, strict mode, type inference, or type-safe patterns across React, Node.js, or full-stack applications."
---

## When to Use
- Writing type-safe TypeScript for frontend or backend
- Designing types for API responses, domain models, or shared contracts
- Using generics, utility types, or conditional types
- Setting up Zod for runtime validation with type inference
- Configuring tsconfig for strict, modern projects
- Debugging type errors or improving type safety

## Core Concepts

### Type Inference vs Explicit Types
- Let TS infer when it gets it right (variables, return types of simple functions)
- Be explicit for function parameters, public API surfaces, and complex return types
- Explicit types serve as documentation and catch refactoring bugs

### Utility Types That Matter
- `Partial<T>` — all properties optional (patch/update payloads)
- `Required<T>` — all properties required
- `Pick<T, K>` — subset of properties (API response shaping)
- `Omit<T, K>` — exclude properties (hide internals)
- `Record<K, V>` — typed dictionary
- `Readonly<T>` — immutable (state, config)
- `ReturnType<T>` — extract function return type
- `Awaited<T>` — unwrap Promise type

## Patterns & Examples

### Domain Models & API Types

```typescript
// Base entity — shared across frontend/backend
interface User {
  id: string;
  email: string;
  name: string;
  role: "admin" | "user" | "editor";
  createdAt: Date;
}

// API request types derived from the base
type CreateUserRequest = Pick<User, "email" | "name"> & { password: string };
type UpdateUserRequest = Partial<Pick<User, "name" | "role">>;
type UserResponse = Omit<User, "createdAt"> & { createdAt: string }; // serialized

// API response wrapper
interface ApiResponse<T> {
  data: T;
  meta?: { page: number; total: number; limit: number };
}

interface ApiError {
  error: string;
  code: string;
  details?: Record<string, string[]>;
}

type ApiResult<T> = { success: true; data: T } | { success: false; error: ApiError };
```

### Generics — Practical Patterns

```typescript
// Generic fetch wrapper with type safety
async function fetchApi<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(`/api${path}`, {
    ...init,
    headers: { "Content-Type": "application/json", ...init?.headers },
  });
  if (!res.ok) throw new ApiError(res.status, await res.json());
  return res.json() as Promise<T>;
}

// Usage — return type is inferred
const user = await fetchApi<User>("/users/123");
const users = await fetchApi<ApiResponse<User[]>>("/users?page=1");

// Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Generic factory
function createStore<T>(initial: T) {
  let state = initial;
  return {
    get: () => state,
    set: (next: Partial<T>) => { state = { ...state, ...next }; },
    reset: () => { state = initial; },
  };
}

const userStore = createStore<User>({ id: "", email: "", name: "", role: "user", createdAt: new Date() });
```

### Zod — Runtime Validation + Type Inference

```typescript
import { z } from "zod";

// Define schema — single source of truth for validation AND types
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2).max(100),
  role: z.enum(["admin", "user", "editor"]).default("user"),
  tags: z.array(z.string()).optional(),
});

// Infer the type — no need to write it manually
type CreateUserInput = z.infer<typeof CreateUserSchema>;
// Equivalent to: { email: string; name: string; role: "admin"|"user"|"editor"; tags?: string[] }

// Validate
const result = CreateUserSchema.safeParse(req.body);
if (!result.success) {
  return res.status(422).json({ errors: result.error.flatten().fieldErrors });
}
const validated: CreateUserInput = result.data; // fully typed

// Environment variables
const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  API_KEY: z.string().min(1),
});
export const env = EnvSchema.parse(process.env);

// API response validation (trust but verify external data)
const UserResponseSchema = z.object({
  id: z.string(),
  email: z.string().email(),
  name: z.string(),
});
const user = UserResponseSchema.parse(await fetchApi("/users/123"));
```

### Discriminated Unions

```typescript
// Pattern: use a literal `type` field to narrow unions
type Event =
  | { type: "click"; x: number; y: number }
  | { type: "keypress"; key: string; modifiers: string[] }
  | { type: "scroll"; direction: "up" | "down"; amount: number };

function handleEvent(event: Event) {
  switch (event.type) {
    case "click":
      console.log(event.x, event.y);    // TS knows x, y exist
      break;
    case "keypress":
      console.log(event.key);           // TS knows key exists
      break;
    case "scroll":
      console.log(event.direction);
      break;
  }
}

// Result type (like Rust's Result<T, E>)
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function divide(a: number, b: number): Result<number, string> {
  if (b === 0) return { ok: false, error: "Division by zero" };
  return { ok: true, value: a / b };
}
```

### Type Guards & Narrowing

```typescript
// Custom type guard
function isApiError(value: unknown): value is ApiError {
  return (
    typeof value === "object" && value !== null &&
    "error" in value && "code" in value
  );
}

// `satisfies` — validate type without widening
const routes = {
  home: "/",
  users: "/users",
  settings: "/settings",
} satisfies Record<string, string>;
// routes.home is typed as "/" (literal), not string

// `as const` for literal types
const ROLES = ["admin", "user", "editor"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "user" | "editor"
```

### React Component Typing

```typescript
// Props with children
interface CardProps {
  title: string;
  variant?: "default" | "outlined";
  children: React.ReactNode;
  onClose?: () => void;
}

function Card({ title, variant = "default", children, onClose }: CardProps) {
  return (
    <div className={`card card--${variant}`}>
      <h2>{title}</h2>
      {onClose && <button onClick={onClose}>×</button>}
      {children}
    </div>
  );
}

// Generic component
interface ListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return <ul>{items.map((item, i) => <li key={keyExtractor(item)}>{renderItem(item, i)}</li>)}</ul>;
}

// Usage — T is inferred from items
<List items={users} renderItem={(user) => <span>{user.name}</span>} keyExtractor={(u) => u.id} />
```

## Common Mistakes
- `any` as an escape hatch — use `unknown` and narrow instead
- Not using `strict: true` — defeats half the point of TypeScript
- Typing everything explicitly — let inference work for local variables
- `as` casts to silence errors — fix the type instead of casting
- Duplicating types instead of deriving with utility types
- Not validating external data at runtime (API responses, env vars) — types don't exist at runtime
- `enum` over union types — unions are simpler and tree-shake better
- `interface` for everything — use `type` for unions, intersections, mapped types; `interface` for objects that might be extended

## Quick Reference

```jsonc
// tsconfig.json — strict modern config
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",           // or "ESNext" for bundled frontend
    "moduleResolution": "NodeNext", // or "bundler" for Vite/webpack
    "strict": true,
    "noUncheckedIndexedAccess": true,  // array[0] is T | undefined
    "exactOptionalProperties": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

```typescript
// Commonly needed type tricks

// Extract array element type
type Item = ArrayType[number];

// Make specific keys optional
type WithOptional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

// Deep readonly
type DeepReadonly<T> = { readonly [K in keyof T]: DeepReadonly<T[K]> };

// String literal union from array
const statuses = ["pending", "active", "closed"] as const;
type Status = (typeof statuses)[number];

// Type-safe Object.keys
function typedKeys<T extends object>(obj: T): (keyof T)[] {
  return Object.keys(obj) as (keyof T)[];
}

// Exhaustive switch check
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${x}`);
}
```

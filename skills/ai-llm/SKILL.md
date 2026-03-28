---
name: ai-llm
description: "Use this skill when building applications that call LLM APIs, implementing prompt engineering, working with embeddings, or setting up RAG pipelines. Trigger when the user mentions Anthropic API, OpenAI API, Claude SDK, prompt design, system/user/assistant messages, few-shot prompting, token limits, embeddings, vector search, or retrieval-augmented generation."
---

## When to Use
- Calling Anthropic or OpenAI APIs from application code
- Designing prompts (system messages, few-shot, chain of thought)
- Managing tokens, context windows, and streaming responses
- Implementing embeddings for search or clustering
- Building RAG (Retrieval-Augmented Generation) pipelines
- Handling LLM API errors, retries, and rate limits

## Core Concepts

### Message Structure
All modern LLM APIs use role-based messages:
- **system**: Sets behavior, persona, constraints. Processed once at the start.
- **user**: The human's input.
- **assistant**: The model's response (also used for few-shot examples).

### Token Management
- 1 token ≈ 4 characters / 0.75 words in English
- Context window = input tokens + output tokens
- Claude: 200K context, Sonnet/Haiku cheaper for high-volume
- GPT-4o: 128K context
- Budget: reserve tokens for output (set `max_tokens`) and leave headroom

### Embedding Use Cases
- **Semantic search**: Find documents similar to a query
- **Clustering**: Group similar items without labels
- **Deduplication**: Find near-duplicate content
- **Classification**: Use embeddings as features for classifiers

## Patterns & Examples

### Anthropic Claude API (Python)

```python
import anthropic

client = anthropic.Anthropic()  # uses ANTHROPIC_API_KEY env var

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system="You are a helpful coding assistant. Be concise.",
    messages=[
        {"role": "user", "content": "Explain the builder pattern in Python with an example."}
    ],
)
print(response.content[0].text)
```

### Anthropic Claude API (TypeScript)

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();  // uses ANTHROPIC_API_KEY env var

const response = await client.messages.create({
  model: "claude-sonnet-4-20250514",
  max_tokens: 1024,
  system: "You are a helpful coding assistant. Be concise.",
  messages: [
    { role: "user", content: "Explain the builder pattern in TypeScript." }
  ],
});
console.log(response.content[0].text);
```

### Streaming Responses

```python
# Python — Anthropic streaming
with client.messages.stream(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": prompt}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

```typescript
// TypeScript — Anthropic streaming
const stream = await client.messages.stream({
  model: "claude-sonnet-4-20250514",
  max_tokens: 1024,
  messages: [{ role: "user", content: prompt }],
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}
```

### Prompt Engineering Patterns

```python
# Few-shot with structured output
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=512,
    system="""Extract structured data from support tickets. Return JSON only.

Example input: "My order #12345 hasn't arrived, it's been 2 weeks"
Example output: {"issue": "delivery_delay", "order_id": "12345", "urgency": "medium"}

Example input: "URGENT: Production server is down, all APIs returning 500"
Example output: {"issue": "outage", "order_id": null, "urgency": "critical"}""",
    messages=[{"role": "user", "content": ticket_text}],
)

# Chain of thought for complex reasoning
system = """Analyze the code for security vulnerabilities.
Think step by step:
1. Identify all user inputs
2. Trace each input through the code
3. Check if inputs are sanitized before use
4. List any vulnerabilities found with severity

Format: JSON array of {vulnerability, severity, line, fix}"""
```

### Tool Use (Function Calling) — Anthropic

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[{
        "name": "get_weather",
        "description": "Get current weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City name"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]},
            },
            "required": ["location"],
        },
    }],
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}],
)

# Check if the model wants to use a tool
for block in response.content:
    if block.type == "tool_use":
        result = call_function(block.name, block.input)
        # Send result back to continue conversation
        messages.append({"role": "assistant", "content": response.content})
        messages.append({
            "role": "user",
            "content": [{"type": "tool_result", "tool_use_id": block.id, "content": str(result)}],
        })
```

### RAG Pipeline

```python
from openai import OpenAI  # for embeddings

openai = OpenAI()

# 1. Chunk documents
def chunk_text(text: str, chunk_size: int = 500, overlap: int = 50) -> list[str]:
    words = text.split()
    chunks = []
    for i in range(0, len(words), chunk_size - overlap):
        chunks.append(" ".join(words[i:i + chunk_size]))
    return chunks

# 2. Generate embeddings
def embed(texts: list[str]) -> list[list[float]]:
    response = openai.embeddings.create(model="text-embedding-3-small", input=texts)
    return [item.embedding for item in response.data]

# 3. Store in vector DB (pgvector example)
await db.execute("""
    INSERT INTO documents (content, embedding)
    VALUES ($1, $2::vector)
""", [chunk, embedding])

# 4. Query: embed question → find similar chunks → pass to LLM
query_embedding = embed([question])[0]
results = await db.fetch("""
    SELECT content, 1 - (embedding <=> $1::vector) AS similarity
    FROM documents
    ORDER BY embedding <=> $1::vector
    LIMIT 5
""", [query_embedding])

context = "\n\n".join(r["content"] for r in results)
answer = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=f"Answer based on this context only:\n\n{context}",
    messages=[{"role": "user", "content": question}],
)
```

### Error Handling & Retries

```python
import anthropic
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(min=1, max=60),
    retry=retry_if_exception_type((
        anthropic.RateLimitError,
        anthropic.InternalServerError,
        anthropic.APIConnectionError,
    )),
)
def call_llm(prompt: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    )
    return response.content[0].text
```

## Common Mistakes
- Putting instructions in user messages instead of system — less reliable
- No `max_tokens` — unexpected costs or truncated responses
- Not handling rate limits — crashes under load instead of backing off
- Embedding query and documents with different models — similarity breaks
- RAG chunks too large (lose precision) or too small (lose context) — aim for 200-500 words
- Not streaming for user-facing apps — perceived latency is high
- Ignoring `stop_reason` — response may be truncated (`end_turn` vs `max_tokens`)
- Stuffing entire documents into context instead of using RAG

## Quick Reference

```bash
# Install SDKs
pip install anthropic openai tenacity
npm i @anthropic-ai/sdk openai

# Test API key
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"claude-sonnet-4-20250514","max_tokens":64,"messages":[{"role":"user","content":"Hi"}]}'

# Token estimation
# English: ~4 chars/token, ~0.75 words/token
# 1K tokens ≈ 750 words ≈ 3000 chars

# Model selection guide
# Claude Opus 4.6    — complex reasoning, coding, analysis
# Claude Sonnet 4.6  — balanced speed/quality, good default
# Claude Haiku 4.5   — fast, cheap, simple tasks, classification
```

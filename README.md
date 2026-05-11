# MCP Advanced Topics · Reference Implementations

Reference implementations of the four most important advanced features in the **Model Context Protocol** (MCP), the open standard created by Anthropic in November 2024 for connecting AI assistants to external tools, data, and services.

These demos were built and verified during the [Anthropic Academy · MCP: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) course (certified 11 May 2026) and operationalized in production at [H3L Consulting](https://h3l.ai) from Quito, Ecuador.

---

## Why this repository

Most MCP examples in the wild cover only the basics (stdio transport + simple tools). Production-grade MCP integrations require the four primitives demonstrated here:

| Demo | MCP Feature | Why it matters |
|------|-------------|----------------|
| [`sampling/`](./sampling) | Sampling (server → client → LLM) | Servers can use Claude without holding API costs · keeps API key on the client side |
| [`notifications/`](./notifications) | Progress notifications + logging | Long-running tools report state to the client · essential for UX in real workflows |
| [`roots/`](./roots) | Roots (sandboxing) | Client declares accessible directories · enterprise-grade security boundary |
| [`transport-http/`](./transport-http) | Streamable HTTP transport | Modern remote transport (2025+) replacing legacy HTTP+SSE · stateless, scalable |

Each demo is **runnable in under 30 seconds** with `uv sync && uv run …` and documented with the exact concept it proves.

---

## Quick start

All demos use [`uv`](https://github.com/astral-sh/uv) for dependency management. Install once:

```bash
pip install uv
```

Then enter any demo and run:

```bash
cd sampling
uv sync
uv run client.py
```

The `roots/` demo requires `ANTHROPIC_API_KEY` and optionally FFmpeg for the video conversion tool.

---

## Demo 1 · Sampling (reverse direction)

The server defines a `summarize` tool that asks the **client's LLM** to do the work:

```python
@mcp.tool()
async def summarize(text_to_summarize: str, ctx: Context):
    result = await ctx.session.create_message(
        messages=[SamplingMessage(role="user",
            content=TextContent(type="text", text=prompt))],
        max_tokens=4000,
        system_prompt="You are a helpful research assistant.",
    )
    return result.content.text
```

The server holds no API key. The client (e.g. Claude Desktop, a custom agent) approves, edits or rejects the sampling request, runs it, and returns the result. This pattern keeps cost and trust on the client side, which is ideal for multi-tenant deployments.

---

## Demo 2 · Notifications (progress + logging)

A long-running `add` tool reports two notification types asynchronously:

```python
@mcp.tool()
async def add(a: int, b: int, ctx: Context) -> int:
    await ctx.info("Preparing to add...")            # logging notification
    await ctx.report_progress(20, 100)               # progress notification

    await asyncio.sleep(2)

    await ctx.info("OK, adding...")
    await ctx.report_progress(80, 100)
    return a + b
```

Notifications are fire-and-forget messages from server to client (not request-result). The client decides how to surface them: progress bars, logs, status indicators.

---

## Demo 3 · Roots (sandboxing)

A CLI chat application where the client passes accessible directories as arguments:

```bash
uv run main.py /home/user/videos /mnt/storage/media
```

Only files under those roots can be read or manipulated. The server exposes three tools (`list_roots`, `read_dir`, `convert_video`) and refuses to operate outside the declared boundaries. This is the canonical pattern for enterprise file-system tools.

---

## Demo 4 · Streamable HTTP transport

The modern transport (2025+) that replaces the legacy HTTP + SSE split. One endpoint, optional streaming, stateless mode for horizontal scaling:

```python
mcp = FastMCP(
    "mcp-server",
    stateless_http=True,
    json_response=True,
)

@mcp.custom_route("/", methods=["GET"])
async def get(request: Request) -> Response:
    with open("index.html") as f:
        return Response(content=f.read(), media_type="text/html")

mcp.run(transport="streamable-http")
```

The included `index.html` provides a minimal browser client to verify the server end-to-end.

---

## Production context

These four primitives back the MCP integrations running in production at [H3L Consulting](https://h3l.ai) (operational audits with AI, base of 332,460 Ecuadorian companies cross-referenced with SRI and Superintendencia de Compañías) and the broader Innova Latam Group LLC ecosystem ([ITSEIA Academy](https://itseia.ai), [Imagemia](https://imagemia.com), [Strata](https://strata.h3l.ai)).

Ten MCP servers run daily in our stack: `filesystem`, `ssh-cpanel`, `sqlite-supercias`, `playwright`, `nanobanana`, `sequential-thinking`, `github`, `gmail`, `drive`, `memory`.

If your organization is exploring Claude integration at partner scale in Latin America, get in touch: [ceo@h3l.ai](mailto:ceo@h3l.ai).

---

## License

The example code is provided as-is for educational purposes. The MCP specification is governed by Anthropic and the Model Context Protocol community.

## Author

Héctor Bolívar Velasco Álvarez · CEO H3L Consulting · Quito, Ecuador
[LinkedIn](https://www.linkedin.com/in/hectorvelascoa) · [h3l.ai/sobre-hector-velasco](https://h3l.ai/sobre-hector-velasco)

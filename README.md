# Pyatitonka MCP Server

[![Glama MCP Connector](https://glama.ai/mcp/connectors/ru.pyatitonka/pyatitonka/badges/card.svg)](https://glama.ai/mcp/connectors/ru.pyatitonka/pyatitonka)

Public read-only remote **Model Context Protocol (MCP)** server for [Pyatitonka](https://pyatitonka.ru) — catalog of 270+ commercial trucks in Russia (3.5t–12t) with RUB pricing, specifications, and leasing calculator.

## Remote Endpoint

- **URL:** `https://pyatitonka.ru/mcp`
- **Transport:** Streamable HTTP (`POST /mcp`)
- **Authentication:** None (public, read-only)
- **Official MCP Registry:** `ru.pyatitonka/pyatitonka`

## Tools

- `poisk_gruzovikov` — filter commercial trucks in stock by make/model, body type, max price in RUB, payload, or gross weight
- `sravnit_po_cene` — price summary (min and median RUB) by truck body type or weight class
- `raschet_lizinga` — Russian commercial truck leasing calculator (monthly payment, VAT 20% & profit tax 25% savings)
- `detali_gruzovika` — detailed specs and equipment for a specific truck

## Client Configuration

```json
{
  "mcpServers": {
    "pyatitonka": {
      "type": "http",
      "url": "https://pyatitonka.ru/mcp"
    }
  }
}
```

## License

MIT

# Spec Intel MCP & API (`spec.novrana.com`)

Deterministic industrial Certificate of Analysis (CoA) and EN 10204 3.1 Mill Test Report (MTR) validator, multi-column horizontal MTR table parser, ASTM E140 hardness equivalence converter (`HRC <-> HBW <-> HV <-> HRB`), Six-Sigma `Cp/Cpk` analyzer, metallurgy weldability calculator (`CEV` / `Pcm`), 8-point lab forgery detector, and Ed25519 cryptographic batch seal registry.

## Live endpoints

- Interactive QC & MTR Sandbox: https://spec.novrana.com
- 60+ Material Standards Directory: https://spec.novrana.com/standards
- Public Ed25519 Verification JWKS: https://spec.novrana.com/.well-known/specverify-keys.json
- OpenAPI 3.1 Specification: [openapi.json](./openapi.json) (`https://spec.novrana.com/openapi.json`)
- Remote Streamable HTTP MCP Server (x402 Base Mainnet USDC): `https://mcp-spec.novrana.com/mcp`
- MCP Server Card: `https://mcp-spec.novrana.com/.well-known/mcp/server-card.json`

## Connect from Claude Desktop, Cursor, Windsurf, or Antigravity

Copy [mcp_config.json](./mcp_config.json) into your MCP client configuration:

```json
{
  "mcpServers": {
    "spec-intel": {
      "type": "streamable-http",
      "url": "https://mcp-spec.novrana.com/mcp"
    }
  }
}
```

Discovery calls (`initialize`, `tools/list`, `prompts/list`) are free. Tool invocations settle per call on Base Mainnet USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) via `https://facilitator.payai.network` with zero charge if a tool returns an error.

## MCP tools & x402 pricing (Base USDC)

| Tool | Price (USDC) | Description |
| :--- | :--- | :--- |
| `evaluate_batch_spec` | `$0.010` | Evaluate batch measurements against 60+ standards + customer overrides (`ASTM E29` half-to-even rounding, unit & `ASTM E140` hardness conversion, `Cp/Cpk`, `CEV/Pcm`, and 8 forgery detectors). |
| `parse_and_validate_coa` | `$0.015` | Parse pasted OCR/PDF/CSV CoA or multi-column horizontal EN 10204 3.1 MTR tables (including multi-specimen `Cp/Cpk` rows and `x100`/`x1000` mill integer scaling) and validate against the matched material standard. |
| `issue_cryptographic_coa_seal` | `$0.025` | Issue an Ed25519-signed batch seal (`coa_...` or `mtr_...`) with scannable QR verification URL (`/v/:sealId`), SVG badge, and printable A4 HTML certificate (`/cert/:sealId`). |
| `verify_coa_authenticity` | `$0.005` | Check Ed25519 signature validity, canonical SHA-256 parameter hash, and live D1 revocation/recall status. |
| `revoke_batch_seal` | `$0.015` | Tenant-isolated post-shipment recall that turns public QR scans at `/v/:sealId` into an immediate red recall warning. |
| `compare_supplier_batches` | `$0.020` | Rank 2 to 10 supplier lots by quality score, Six-Sigma `Cpk`, pass rate, and parameter spread. |
| `evaluate_batches_bulk` | `$0.008 * N` | Evaluate 1 to 50 batches in a single call. |
| `get_material_standard` | `$0.005` | Inspect chemical, mechanical, physical, or microbiological tolerances across 60+ built-in industrial standards. |

## Deterministic checks included

1. ASTM E29 section 6.4 half-to-even rounding (`0.044 -> 0.04` conforms vs `0.046 -> 0.05` rejects on `<= 0.04%` Phosphorus; exact BigInt decimal parity avoids IEEE-754 float drift on `0.045` ties).
2. Multi-column horizontal EN 10204 3.1 MTR table parsing across pipe, TSV, CSV, and whitespace-aligned tables, split 2-row header/unit layouts, `x100`/`x1000` (`10^-2`/`10^-3`) integer mill scaling, and multi-specimen aggregation into `samples[]` for automatic Six-Sigma `Cp/Cpk`.
3. Unit canonicalization across `% <-> ppm <-> mg/kg <-> ppb`, `MPa <-> N/mm2 <-> ksi <-> psi`, `cP <-> mPa.s`, `g/cm3 <-> kg/m3`, non-linear ASTM E140 metallic hardness equivalence (`HRC <-> HBW <-> HV <-> HRB`, including NACE MR0175 cross-scale overrides), plus qualitative microbiology matching (`ND`, `Absent/25g`, `Negative`, `< 10 CFU/g`).
4. Six-Sigma capability (`mean`, `stdDev`, `Cp`, `Cpk`) classified under IATF 16949 (`SIX_SIGMA >= 1.67`, `CAPABLE >= 1.33`, `MARGINAL >= 1.00`, `INCAPABLE < 1.00`).
5. Metallurgy weldability (`IIW CEV` and `Ito-Bessyo Pcm`) and 8 forgery/anomaly detectors:
   - `YIELD_EXCEEDS_TENSILE` (`Rp0.2 > Rm`)
   - `SUSPICIOUS_YIELD_TENSILE_RATIO` (`Rp0.2 / Rm > 0.98` on metals)
   - `COMPOSITION_SUM_OVER_100` (mass sum `> 100.2%` or `Dry Matter % + Moisture % > 100.5%`)
   - `DECLARED_CEV_MISMATCH` (`|declaredCEV - computedCEV| > 0.02`)
   - `BOUNDARY_CLAMPING_ANOMALY` (`>= 3` parameters equal exact min/max limits to 3+ significant figures)
   - `MISSING_EN10204_3_1_TRACEABILITY` (EN 10204 3.1 missing heat/lot traceability)
   - `ZERO_VARIANCE_MULTI_SAMPLE` (`n >= 3` continuous samples identical to 4+ significant figures)
   - `HARDNESS_TENSILE_INCONSISTENCY` (`> 40%` divergence between measured UTS and ASTM A370 `3.45 * HBW` hardness-implied UTS on carbon/low-alloy steels)

## n8n workflow template

Import [n8n/incoming-coa-mtr-qc-gate.workflow.json](./n8n/incoming-coa-mtr-qc-gate.workflow.json) into n8n to run an automated incoming CoA/MTR webhook gate that validates supplier lab reports, blocks non-conforming heats into quarantine, and issues Ed25519 QR seals for approved batches.

## License

[MIT](./LICENSE)

# Umbralon: Fullstack Systems Workbench, Retrieval Evaluation, and API Verification Engine

Author: **NAHIAN AKHTAR** · Systems Design, Protocol, ML and Applied AI Engineer (New York, USA) · [subvenyx.com](https://subvenyx.com/)

Zero dependency TypeScript and Node.js 22 ESM systems workbench and streaming retrieval evaluation gateway combining JSON Schema tool validation, PII and credential redaction, cosine n gram semantic LRU caching, token budget sliding window rate limiting, OpenTelemetry (`OTLP/JSON`) trace export, pairwise regression diffing, and REST plus Server Sent Events (`SSE`) streaming.

## Golden Evaluation Benchmarks

| Metric or Subsystem | Measured Value | Specification |
| :--- | ---: | :--- |
| Golden Evaluation Cases | `120` | Multi domain retrieval and distractor suite (`12/12` `node:test` suites) |
| Faithfulness | `1.0000` (`100.0%`) | Claim lexical entailment against retrieved chunks |
| Context Precision (`AP@2`) | `0.9750` (`97.5%`) | Rank weighted precision across top retrieved chunks |
| Recall (`R@2`) | `1.0000` (`100.0%`) | Relevant document coverage in top retrieval window |
| Semantic LRU Cache Hit Rate | `96.67%` | Exact plus 256 dimensional L2 cosine n gram similarity |
| Pipeline Median and Tail Latency | `0.1246 ms` / `0.4468 ms` | Validator, RateLimiter, Cache, CircuitBreaker, OTLP Span, and Evaluator |
| Evaluation Throughput | `5,456.0 cases/s` | Zero external runtime dependencies on Node.js 22 |

## Quickstart

```bash
npm test
npm run bench
npx umbralon diff baseline.json candidate.json --format markdown --otlp-out diff.otlp.json
```

## SDK Usage

```js
import { createStudioServer } from "umbralon";

const studio = createStudioServer({
  topK: 5,
  rateLimiterOptions: { windowMs: 60000, maxRequestsPerWindow: 60, maxTokensPerWindow: 12000 },
});
const { url } = await studio.listen(8095, "127.0.0.1");
```

## License

Apache License, Version 2.0. Copyright (c) 2026 Nahian Akhtar, Subvenyx Systems International.

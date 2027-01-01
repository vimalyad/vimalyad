<p align="center">
  <a href="https://vimalyad.github.io/"><img src="assets/banner.svg" alt="Vimal Kumar Yadav · Backend and systems engineer" width="100%"></a>
</p>

<p align="center">
  <a href="https://vimalyad.github.io/">Portfolio</a> &nbsp; · &nbsp;
  <a href="https://vimalyad.github.io/resume.pdf">Résumé</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/vimal-kumar-yadav-58a7a5316/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/VimalYad_2907/">LeetCode</a> &nbsp; · &nbsp;
  <a href="mailto:vimalyadavkr001@gmail.com">Email</a>
</p>

I build databases, backend services and tools for AI systems. I like starting with a failure I can reproduce. What survives a database crash? What happens when two disconnected machines edit the same row? How do you know a streamed response actually finished?

I'm an MTS intern at **ArcFront** in Bengaluru, building training environments for AI agents and tools that verify fixes in a browser. Previously I worked on test automation at **Neeto** and co-founded **Bricks Education**. I study computer science at Scaler School of Technology and BITS Pilani.

## Six projects to explore

| Project | Engineering question | Where to start |
| :--- | :--- | :--- |
| **[PageVaultDB](https://github.com/vimalyad/pagevault-db)** · Java | How does a SQL engine restore committed changes after a crash? | Follow the [write-ahead log and recovery passes](https://github.com/vimalyad/pagevault-db/tree/main/src/main/java/com/versiondb/wal). |
| **[RowWeave](https://github.com/vimalyad/rowweave-db)** · Rust | Can peers edit rows offline and agree on a result without a coordinator? | See how [cell-level merges](https://github.com/vimalyad/rowweave-db/blob/main/crates/crdt/src/merge.rs) resolve competing writes. |
| **[Vimal Code](https://github.com/vimalyad/vimal-code)** · Java | What if a stream fails after the gateway has already returned HTTP 200? | The [delivery tests](https://github.com/vimalyad/vimal-code/blob/main/src/test/java/dev/vimalcode/GatewayDeliveryTest.java) cover partial responses and disconnects. |
| **[Typeahead](https://github.com/vimalyad/typeahead)** · Java | How do you serve popular prefixes without repeating the same work on cache misses? | Compare [direct and proxied load tests](https://github.com/vimalyad/typeahead/blob/main/load-test/RESULTS.md) for a trie backed by sharded Redis. |
| **[Accura](https://github.com/vimalyad/accura)** · TypeScript | How can a browser agent check that a price or URL appeared on the page? | Inspect the [evidence checks](https://github.com/vimalyad/accura/blob/main/packages/verify/src/grounding.ts) and [completion tests](https://github.com/vimalyad/accura/blob/main/packages/agent/tests/done-gate.test.ts). |
| **[KV Cache Compression](https://github.com/vimalyad/kv-cache-compression)** · Python | When does compressing an attention cache break long-context retrieval? | Read the [paper](https://github.com/vimalyad/kv-cache-compression/blob/main/docs/paper/main.pdf) and inspect the [recorded experiments](https://github.com/vimalyad/kv-cache-compression/tree/main/results). |

## One result worth reproducing

In a [single-needle retrieval experiment](https://github.com/vimalyad/kv-cache-compression/blob/main/results/needle_Qwen2.5-7B-Instruct_1795635391.json) on Qwen2.5-7B-Instruct, simulated INT4 quantization of the prefill cache recovered the passkey in **0 of 120 trials**. Centering the keys and values before quantization brought that to **120 of 120**. The experiment measures retrieval on this workload. Storage and latency have separate benchmarks.

## Open source

- [Meilisearch Java SDK #906](https://github.com/meilisearch/meilisearch-java/pull/906) · Added support for query vectors and index renaming.
- [Kornia #4455](https://github.com/kornia/kornia/pull/4455) · Routed large singular-value decompositions through the CPU when running on Apple GPUs.

## Public GitHub activity

<a href="https://github.com/vimalyad/github-stats"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/vimalyad/github-stats/master/stats-static.svg?v=2"><img src="https://raw.githubusercontent.com/vimalyad/github-stats/master/stats.svg?v=2" alt="Public contributions, current streak, longest streak and repository languages for vimalyad" width="100%"></picture></a>

[How the numbers are calculated](https://github.com/vimalyad/github-stats#counting-rules) · [All public repositories](https://github.com/vimalyad?tab=repositories)

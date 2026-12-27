# PALIONCORE | Research & product evidence

## PALIONCORE in plain English

**What are we building?**
PALION is designed to keep your information, work and conversations connected across your devices.

**Why is it different?**
Instead of repeatedly copying and processing the same information, NATIVIUM aims to reuse what is already available and retrieve only what's missing.

**What does that mean for you?**
Imagine starting a task on your computer and continuing it on your phone, without having to rebuild your context or manage multiple copies of the same information.

**Where are we today?**
Promising virtual experiments, with real-device and product validation still to come.

**Continuous Evolution over Continuous Replacement (CE > CR).**

PALIONCORE Pty Ltd is developing PALION, a Personal Artificial Life Intelligence Operating Network. Our aim is to make information useful across authorised devices and workflows without unnecessary duplication, while preserving human control.

NATIVIUM™ is our information representation and reuse research programme. We are evaluating whether reducing repeated information handling can improve the total cost and responsiveness of an intelligent system, rather than simply requiring better hardware.

**Evidence status: 27 December 2026.** This repository is a results and product-direction summary, not a software release. The figures below are internally measured exploratory results from synthetic prototypes; they are not measurements of a deployed PALION system or independently qualified NATIVIUM.

## Research scorecards

Lower is better for time, storage, memory and transfer. All comparison arms had the same requested output within each test. Meaningful losses are included. MB is decimal; MiB is binary.

### 1. Local retained information and retrieval

A controlled synthetic one-million-record workload, with one million repeated logical requests using equivalent whole-request caching.

| Metric | Conventional indexed SQLite | NATIVIUM research candidate |
|---|---:|---:|
| Retained storage | 115.79 MB | 102.80 MB |
| Retrieval CPU time | 0.099 s | 0.088 s |
| Retrieval elapsed time | 0.099 s | 0.088 s |
| Full process elapsed time | 0.151 s | 0.131 s |
| Peak process memory | 14.88 MiB | 14.85 MiB |
| Exact requested values | 100% | 100% |

Medians of three fresh processes per arm. This is repeated retrieval with warm application caching, not one million independent AI inferences. Generic caching benefits both arms. A separate varied, fully unique workload was less favourable: the later selective research candidate retained 112.91 MB against 123.48 MB for ordinary SQLite but took 0.630 s against 0.476 s for the full process and used more peak memory (22.27 vs 16.95 MiB). The two workloads are different tests.

### 2. Virtual streaming and reuse

10,000 synthetic files, equivalent to 40 MB of requested logical output. Two processes on one hosted Linux computer communicated through local TCP, with application-level transfer paced to approximately 100 Mbit/s. Medians of three runs per condition. A full stream retains no receiver cache; the reuse comparisons retain information for subsequent requests.

| Workload | Comparison | Initial receiver reuse | Data sent incl. metadata | Full elapsed |
|---|---|---:|---:|---:|
| High sharing | Full stream | 0% | 40.486 MB | 3.281 s |
| High sharing | SQLite-based reuse | 0% | 0.678 MB | 0.273 s |
| High sharing | NATIVIUM research candidate | 0% | 0.678 MB | 0.165 s |
| Fully unique | Full stream | 0% | 41.760 MB | 3.383 s |
| Fully unique | SQLite whole-file reuse | 90% | 5.760 MB | 0.573 s |
| Fully unique | SQLite-based reuse | 90% | 5.760 MB | 0.674 s |
| Fully unique | NATIVIUM research candidate | 90% | 5.760 MB | 0.552 s |
| Fully unique | NATIVIUM research candidate | 0% | 41.760 MB | 3.443 s |

Across 120 unrestricted and paced exploratory runs, 1.2 million requested file reconstructions matched their expected content. On the highly shared workload, both information-reuse arms reduced bytes sent by more than 98% relative to the full stream; the reduction is not unique to our approach. The candidate was slower than full streaming on the fully unique cold workload. Unrestricted local streaming also favoured conventional full streaming.

This is not a real Internet transfer or hardware-to-hardware benchmark, and no additional exported files were written. It does not establish performance against third-party file managers.

### 3. Combined virtual network prototype

Three concurrent virtual client processes and a server on one Linux host, each with a 128 MiB process address-space ceiling, running on one shared CPU core. The constrained profile used approximately 10 Mbit/s application pacing per connection and a synthetic delay.

The prototype connects a bounded language interpretation task, contextual selection, information acquisition, verified reconstruction and a backend output descriptor. All arms use the same taught meanings and validation; this is not a deployed PALION interface or a general-purpose language model.

| Workload | Comparison | Total retained storage | Batch elapsed | Combined CPU | Bidirectional application traffic | Peak server RAM | Worst client peak RAM |
|---|---|---:|---:|---:|---:|---:|---:|
| High sharing | Whole-file SQLite | 41.767 MB | 1.719 s | 0.435 s | 0.867 MB | 20.750 MiB | 17.375 MiB |
| High sharing | SQLite-based reuse | 2.335 MB | 1.720 s | 0.497 s | 0.682 MB | 21.500 MiB | 17.375 MiB |
| High sharing | NATIVIUM research candidate | **1.011 MB** | **1.669 s** | **0.397 s** | 0.682 MB | **16.816 MiB** | **16.625 MiB** |
| Fully unique | Whole-file SQLite | **41.767 MB** | 1.719 s | 0.452 s | **0.867 MB** | 20.750 MiB | 21.000 MiB |
| Fully unique | SQLite-based reuse | 58.073 MB | 1.821 s | 0.535 s | 0.947 MB | 23.000 MiB | 21.000 MiB |
| Fully unique | NATIVIUM research candidate | 42.383 MB | 1.719 s | 0.431 s | 0.947 MB | 16.824 MiB | 20.250 MiB |

Medians of three runs per condition; storage includes the source and all client caches, CPU sums the server and clients, traffic includes application framing but not physical network headers. The initial candidate encountered a memory-limit failure on the fully unique workload. After a correction, all 36 matched reruns completed with 12,960 exact verified outputs and 540 synthetic refusals or abstentions.

On this highly shared corpus, combined retained storage was 97.6% lower than whole-file SQLite and approximately 57% lower than the stronger SQLite reuse comparator. The two reuse arms sent the same amount of data; a small elapsed-time difference is not statistically established. On fully unique data, the candidate retained slightly more storage and transferred more information than whole-file SQLite. These are workload-specific results, not universal improvements.

## Product direction: operational handover

PALIONCORE is exploring operational handovers as an initial practical application. For example, a supervisor could review a structured handover that identifies outstanding work, its accountable owner and the relevant source information. A later authorised shift could resume that same information rather than manually rebuilding context.

This is an illustrative product use case, not a customer deployment or evidence of measured business savings. A future pilot would assess handover accuracy, time saved, missed-item detection and customer willingness to pay using appropriately authorised data and human review.

## Trust and assurance

Our design principles are identity, continuity, presence, guidance, trust and momentum. The user remains in control of their information. Access, provenance, revision and permissions must remain valid across devices and updates.

The prototypes include bounded synthetic correctness and refusal checks. We do not claim that these establish production security, vulnerability resistance, privacy compliance or independent assurance. Independent assessment, cross-device continuation, installed product integration and operational qualification are outstanding.

## Next evidence milestones

| Milestone | Status |
|---|---|
| Synthetic local and virtual mechanism experiments | Internally measured |
| Synthetic combined virtual prototype | Internally measured |
| Matched physical-device / cloud transfer comparison | Not yet measured |
| Cross-device continuity with a changed source and permissions | Not yet demonstrated by these tests |
| Independent reproduction and integrated product qualification | Pending |
| Customer handover pilot and business outcomes | Not measured |

Future controls will include established file-transfer tools such as Rustyfiles and Robocopy where appropriate, and ordinary incremental reuse mechanisms. No results against these products are claimed here.

## About this repository

Results summaries only. Source code, internal implementation details, raw test fixtures, engineering records, infrastructure details and protected information are not included. The restricted evidence is retained for authorised review. No download, product availability or patent claim is made by these scorecards.

PALIONCORE Pty Ltd · [palioncore.com](https://palioncore.com/)

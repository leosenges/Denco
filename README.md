DENCO
DENCO is a research prototype for breath pre-screening. It is not a diagnostic device, and clinical performance has not yet been established.

Current status
Hardware: ESP32, SDP810 (flow sensing), BME690 (gas sensing).

Milestone: sensor repeatability across devices, blanks, and days.

Intelligence layer: DIA (Intelligence Agent), an autonomous L4 agent running locally on modest hardware (tested on legacy x86 with 28 GB DDR3) with a quantized Qwen 7B core and a native knowledge graph.

What this means: the current work is about demonstrating that the sensor signal is stable and reproducible, and that DIA can learn and connect knowledge — not about clinical validation or diagnostic claims.

What DENCO is
A research platform for exploring breath-based pre-screening.

A system that acquires, stores, and processes sensor signals (VOCs, flow) under controlled conditions.

A work-in-progress toward repeatable measurements, with an autonomous agent (DIA) that maintains a semantic knowledge graph and explains its reasoning.

What DENCO is not
Not a diagnostic device. No clinical performance has been established.

Not a validated medical product. No regulatory clearance, no clinical trials, no diagnostic claims.

Not a substitute for clinical judgment. Any output is research-grade and must not be used for medical decisions.

Architecture (current)
Layer	Component
Acquisition	ESP32, SDP810, BME690
Transport	IoT protocols (MQTT, WebSocket, BLE)
Storage	PostgreSQL (raw samples), TimescaleDB (time-series)
Processing	DENCO pipeline (signal processing, feature extraction)
Intelligence	DIA (L4 agent), Qwen 7B (quantized), semantic knowledge graph
Interface	Flask dashboard, APIs
Security	RBAC, prepared statements, form validation
DIA (Intelligence Agent)
DIA is an autonomous L4 agent (L4_SELF_EVOLUTION) designed for ultra-low-power Edge AI. It runs locally on modest hardware and is coupled to a large native knowledge graph.

Current evolution (DIA dashboard)
Autonomous cycles completed: 450+ optimization and self-research cycles.

Active knowledge base: 34,000+ dynamic entries (16.2M+ words).

Semantic graph: 6,700+ structured concepts with 57,000+ cross-domain interrelations in real time.

Noise filter: autonomous removal of redundant tokens and stop-words directly on the graph to prevent RAM saturation.

Black-box architecture (private components)
To protect the intellectual property of the SaMD device, critical components operate as local binary/private modules, communicated through the Brain Server v3.0 (Python 3.11, Port 5001).

Semantic Knowledge Base (Atomic JSON Graph): DIA's knowledge resides in a constantly expanding JSON structure, protected by an Atomic Write Protocol (write-tmp → fsync → atomic rename) that mitigates link corruption on power loss or thread failures.

Intent & Emotion Engine: an intermediate processor analyzes the user's intentions and emotional curves (classified as Curiosity, Urgency, Validation) to dynamically modulate the LLM inference temperature (0.1 for strict technical audits, 0.7 for explanatory XAI analogies).

Resilience & Self-Defense (Circuit Breaker): hot monitoring that mitigates systemic collapses. If DIA detects a base-code assertion failure ratio ≥ 25% or 5 consecutive errors, the Circuit Breaker freezes automatic deployment, activates the Meta-Skip mechanism to isolate the failure source, and emits local telemetry alerts.

Data flow and cross-domain connections
text
[Physical sensors BME/SDP] → [Raw samples in PostgreSQL]
                                      ↓
[Semantic JSON Graph] 🔀 [Qwen 7B inference (variable temp)] → [Medical XAI explainability]
                                      ↓
                    [Auto-Debug pipeline (action_audit.jsonl)]
Repository layout
firmware/ — ESP32 firmware, sensor drivers, acquisition loop.

pipeline/ — signal processing, feature extraction, model training (retrain_v56.py uses fixed hyperparameters: 200 trees, depth 15).

dashboard/ — Flask interface, APIs.

dia/ — DIA agent, semantic graph, Brain Server v3.0.

docs/ — protocol, calibration, and validation notes.

data/ — sample datasets and blank runs.

Getting started
Flash the ESP32 firmware (firmware/).

Start the PostgreSQL/TimescaleDB instance and the dashboard (dashboard/).

Start the Brain Server v3.0 (dia/, port 5001).

Run a blank acquisition and a sample acquisition.

Inspect repeatability metrics in pipeline/.

Repeatability milestone
The current milestone is sensor repeatability across devices, blanks, and days. Success criteria:

Across devices: consistent signal across multiple ESP32 + SDP810 + BME690 units.

Across blanks: stable baseline with no sample.

Across days: drift within acceptable bounds over repeated runs.

Limitations
No clinical validation.

No diagnostic claims.

No regulatory clearance.

Sensor repeatability is still being established.

Models use fixed hyperparameters; no hyperparameter search is performed in the current pipeline (retrain_v56.py: 200 trees, depth 15).

DIA's knowledge graph grows autonomously; not all inferred relations are clinically verified.

Contributing
Keep changes small and documented.

Do not introduce diagnostic claims in code, docs, or UI.

Report repeatability results with device, blank, and day metadata.

Respect the atomic write protocol for the semantic graph.

License
Research prototype. License to be defined.

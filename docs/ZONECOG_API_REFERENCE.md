# ZoneCog API Reference

Complete API reference for all 40 registered ZoneCog service interfaces.

**Services**: 40 registered via `createDecorator<I*>()`
**Source**: `src/sql/workbench/services/zonecog/common/`
**Registration**: `registerSingleton()` in `zonecog.contribution.ts`

## Table of Contents

### Core Services
- [`IZoneCogService`](#izonecogservice) — Primary cognitive protocol engine
- [`IHypergraphStore`](#ihypergraphstore) — In-memory hypergraph store
- [`ICognitiveMembraneService`](#icognitivemembraneservice) — P-System membrane triad
- [`ICognitiveLoopService`](#icognitiveloopservice) — Autonomous perceive-attend-think-act-reflect loop
- [`ICognitiveTraceService`](#icognitivetraceservice) — Query trace recording and replay
- [`IAphroditeService`](#iaphroditeservice) — Aphrodite LLM engine client
- [`ILLMProviderService`](#illmproviderservice) — Pluggable LLM provider manager
- [`IECANAttentionService`](#iecanattentionservice) — Economic Attention Networks

### Intelligence Layer
- [`IPLNReasoningService`](#iplnreasoningservice) — Probabilistic Logic Networks
- [`IDTESNService`](#idtesnservice) — Deep Tree Echo State Networks
- [`IAAROrchestrationService`](#iaarorchestrationservice) — Agent-Arena-Relation orchestration
- [`ISchemaPerceptionService`](#ischemaperceptionservice) — Database schema perception
- [`ISchemaEvolutionService`](#ischemaevolutionservice) — Schema evolution tracking
- [`IEmbodiedCognitionService`](#iembodiedcognitionservice) — Embodied cognition grounding
- [`ISensorimotorBindingService`](#isensorimotorbindingservice) — DTESN sensorimotor binding
- [`ICognitiveProvenanceService`](#icognitiveprovenanceservice) — Decision audit trail

### Cognitive Agents
- [`ISQLAnalyzerAgent`](#isqlanalyzeragent) — SQL query analysis
- [`ISchemaReasonerAgent`](#ischemareasonerAgent) — Schema understanding
- [`IPerformanceAdvisorAgent`](#iperformanceadvisoragent) — Query optimization advisor
- [`IDataPatternAgent`](#idatapatternagent) — Statistical pattern recognition
- [`INaturalLanguageAgent`](#inaturallanguageagent) — Natural language to SQL

### Storage Services
- [`IHypergraphPersistenceService`](#ihypergraphpersistenceservice) — Durable hypergraph storage
- [`IRocksDbPersistenceService`](#irocksdbpersistenceservice) — RocksDB WASM backend
- [`IHypergraphSemanticSearchService`](#ihypergraphsemanticsearchservice) — Embedding-based search

### Integration & Collaboration
- [`IAtomSpaceBackendService`](#iatomspacebackendservice) — Native AtomSpace backend
- [`IAtomSpaceTransportService`](#iatomspacetransportservice) — Python bridge transport
- [`IFlareCogService`](#iflarecogservice) — Distributed cluster coordination
- [`IFederatedQueryService`](#ifederatedqueryservice) — Federated hypergraph queries
- [`ICognitiveWorkspaceService`](#icognitiveworkspaceservice) — Working/episodic memory
- [`ICollaborationBackendService`](#icollaborationbackendservice) — Multi-user collaboration
- [`ICollaborativeReasoningService`](#icollaborativereasoningservice) — Shared reasoning transcript
- [`ISharedCognitionService`](#isharedcognitionservice) — Same-machine hypergraph sync

### Advanced Services
- [`ICognitiveWorkflowAutomationService`](#icognitiveworkflowautomationservice) — Workflow DSL execution
- [`ICognitiveAnalyticsService`](#icognitiveanalyticsservice) — Performance metrics
- [`ICognitiveInsightsService`](#icognitiveinsightsservice) — Auto-generated insights
- [`IHypergraphVisualizationService`](#ihypergraphvisualizationservice) — Shared visualization substrate
- [`IAutognosisService`](#iautognosisservice) — Meta-cognitive self-monitoring
- [`IAgiStudioService`](#iagistudioservice) — Hierarchical autonomous agents
- [`IUserInteractionLearningService`](#iuserinteractionlearningservice) — Behavioral learning
- [`IHyperonService`](#ihyperonservice) — MeTTa interpreter integration

---

## Core Services

### `IZoneCogService`

**Decorator**: `'zonecogService'`
**File**: `src/sql/workbench/services/zonecog/common/zonecogService.ts`

The primary cognitive protocol engine. Implements the full Zone-Cog thinking sequence (Initial Engagement, Problem Space Exploration, Hypothesis Generation, Natural Discovery, Testing & Verification, Knowledge Synthesis, Response). Processes queries through the multi-phase cognitive pipeline with streaming phase and token events.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| initialize | `(): Promise<void>` | Initialize the Zone-Cog cognitive framework |
| processQuery | `(query: string): Promise<ZoneCogResponse>` | Process a query through the full thinking protocol |
| getCognitiveState | `(): ZoneCogState` | Get current cognitive state (load, context, membrane health) |
| setThinkingMode | `(enabled: boolean): void` | Enable or disable comprehensive thinking mode |
| getHypergraphStore | `(): IHypergraphStore` | Get the underlying hypergraph store for direct access |
| getQueryHistory | `(): Array<{ query: string; timestamp: number }>` | Get session query history |
| reset | `(): void` | Clear query history, reset cognitive load, clear context |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeCognitiveState | `Event<ZoneCogState>` | Cognitive state changes (load, context, thinking mode) |
| onDidProcessQuery | `Event<ZoneCogResponse>` | A cognitive processing cycle completed |
| onDidCompleteThinkingPhase | `Event<ThinkingPhase>` | A thinking phase finished during streaming |
| onDidStreamResponseToken | `Event<{ query: string; token: string }>` | Incremental response chunk from the active LLM provider |

#### Key Types

- **`ZoneCogState`** — `{ isInitialized, thinkingModeEnabled, currentContext, cognitiveLoad: [0,1], hypergraphNodeCount, membraneHealthy }`
- **`ZoneCogResponse`** — `{ thinking, phases: ThinkingPhase[], response, confidence: [0,1], metadata: { queryComplexity, thinkingDepth, processingTime, relatedNodes } }`
- **`ThinkingPhase`** — `{ name, content, durationMs }`
- **`QueryComplexity`** — `'simple' | 'moderate' | 'complex'`
- **`ThinkingDepth`** — `'shallow' | 'moderate' | 'deep'`

---

### `IHypergraphStore`

**Decorator**: `'hypergraphStore'`
**File**: `src/sql/workbench/services/zonecog/common/zonecogService.ts`

In-memory hypergraph store following the EchoCog HypergraphNode standard. Provides CRUD operations for nodes and typed links, salience-based ranking, and change events.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| addNode | `(node: HypergraphNode): void` | Add a node with an explicit ID |
| addNode | `(node: Omit<HypergraphNode, 'id'>): HypergraphNode` | Add a node and get an auto-generated ID back |
| getNode | `(id: string): HypergraphNode \| undefined` | Retrieve a node by ID |
| updateNode | `(id: string, patch: Partial<Omit<HypergraphNode, 'id'>>): HypergraphNode \| undefined` | Partially update a node |
| removeNode | `(id: string): boolean` | Remove a node by ID |
| getNodesByType | `(nodeType: string): HypergraphNode[]` | Get all nodes of a given type |
| findNodesByType | `(nodeType: string): HypergraphNode[]` | Alias for getNodesByType |
| getAllNodes | `(): HypergraphNode[]` | Get all nodes in the store |
| addLink | `(link: HypergraphLink): void` | Add a typed link between nodes |
| getLink | `(id: string): HypergraphLink \| undefined` | Retrieve a link by ID |
| removeLink | `(id: string): boolean` | Remove a link by ID |
| getLinksByType | `(linkType: string): HypergraphLink[]` | Get all links of a given type |
| getLinksForNode | `(nodeId: string): HypergraphLink[]` | Get all links involving a node (O(1) via adjacency index) |
| getTopSalientNodes | `(n: number): HypergraphNode[]` | Get the top N nodes by salience_score |
| decayAllSalience | `(factor: number): void` | Multiply all salience scores by a decay factor |
| clear | `(): void` | Remove all nodes and links |
| nodeCount | `(): number` | Current number of nodes |
| linkCount | `(): number` | Current number of links |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeNode | `Event<HypergraphNode>` | A node was added, updated, or removed |
| onDidChangeLink | `Event<HypergraphLink>` | A link was added or removed |

#### Key Types

- **`HypergraphNode`** — `{ id, node_type, content, links: string[], metadata: Record<string, unknown>, salience_score: [0,1] }`
- **`HypergraphLink`** — `{ id, link_type, outgoing: string[], metadata: Record<string, unknown> }`

---

### `ICognitiveMembraneService`

**Decorator**: `'cognitiveMembraneService'`
**File**: `src/sql/workbench/services/zonecog/common/zonecogService.ts`

Implements the Cerebral / Somatic / Autonomic triad architecture mapped from the P-System Membrane model. Tracks activity and errors per triad, provides health monitoring, and supports autonomic self-healing through error-halving recovery.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| recordActivity | `(triad: MembraneTriad): void` | Report an activity in the given triad |
| recordError | `(triad: MembraneTriad, message: string): void` | Report an error in the given triad |
| getStatus | `(triad: MembraneTriad): MembraneStatus` | Get status for a single triad |
| getActivity | `(triad: MembraneTriad): number` | Get cumulative activity count for a triad |
| getAllStatuses | `(): MembraneStatus[]` | Get status for all three triads |
| isSystemHealthy | `(): boolean` | Check if all membranes are healthy |
| resetErrors | `(triad: MembraneTriad): void` | Reset error counts for a triad |
| attemptRecovery | `(triad: MembraneTriad): boolean` | Halve accumulated error count (autonomic self-healing) |
| getTriadBalance | `(): MembraneTriadBalance` | Analyze activity distribution; detect imbalance (>60% in one triad) |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeMembraneStatus | `Event<MembraneStatus>` | A triad's status changed (activity, error, health) |

#### Key Types

- **`MembraneTriad`** — `'cerebral' | 'somatic' | 'autonomic'`
- **`MembraneStatus`** — `{ triad, healthy, activeProcesses, errorCount, lastActivity }`
- **`MembraneTriadBalance`** — `{ activityDistribution: Record<MembraneTriad, number>, dominantTriad, imbalanceRatio, imbalanced }`

---

### `ICognitiveLoopService`

**Decorator**: `'cognitiveLoopService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveLoop.ts`

The autonomous heartbeat of the Zone-Cog system. Orchestrates a continuous perceive-attend-think-act-reflect cycle on a configurable interval (default 5s). Includes a watchdog timer for hang recovery, distributed cluster mode (FlareCog Phase C) with leader election, global ECAN aggregation, and collective intelligence.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| start | `(): void` | Start the cognitive loop |
| stop | `(): void` | Stop the cognitive loop |
| pause | `(): void` | Pause the loop (iterations skipped until resumed) |
| resume | `(): void` | Resume a paused loop |
| runOnce | `(): Promise<CognitiveLoopIteration>` | Run exactly one iteration |
| setTickInterval | `(ms: number): void` | Set tick interval (minimum 1000ms) |
| getState | `(): CognitiveLoopState` | Get current loop state |
| getRecentIterations | `(limit?: number): CognitiveLoopIteration[]` | Get last N completed iterations |
| reset | `(): void` | Stop loop, clear history and counters |
| enableDistributedMode | `(nodeId: string, nodeName: string): void` | Join the cognitive cluster |
| disableDistributedMode | `(): void` | Leave the cluster |
| registerClusterNode | `(node: ...): void` | Register a remote node |
| unregisterClusterNode | `(nodeId: string): void` | Unregister a remote node |
| getClusterSyncState | `(): ClusterSyncState` | Get cluster synchronization state |
| syncWithCluster | `(): Promise<void>` | Synchronize iteration with the cluster |
| proposeAsLeader | `(): Promise<boolean>` | Propose this node as cluster leader |
| handleLeaderFailover | `(): Promise<void>` | Handle failover when current leader fails |
| getGlobalECANState | `(): GlobalECANState` | Get attention state aggregated across cluster |
| contributeToGlobalAttention | `(nodeIds: string[]): void` | Contribute local attention focus to global ECAN |
| aggregateCollectiveIntelligence | `(topic: string, localContribution: unknown): Promise<CollectiveIntelligenceResult>` | Aggregate intelligence from all cluster nodes |
| getDistributedStats | `(): { nodeCount, synchronizedNodeCount, ... }` | Get distributed loop statistics |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidCompleteIteration | `Event<CognitiveLoopIteration>` | An iteration completed |
| onDidChangeState | `Event<CognitiveLoopState>` | Loop state changed (start/stop/pause) |
| onDidChangeClusterSync | `Event<ClusterSyncState>` | Cluster sync state changed |
| onDidUpdateGlobalAttention | `Event<GlobalECANState>` | Global attention updated |
| onDidAggregateCollectiveIntelligence | `Event<CollectiveIntelligenceResult>` | Collective intelligence aggregated |

#### Key Types

- **`CognitiveLoopIteration`** — `{ iteration, startTime, durationMs, phases: CognitiveLoopPhase[], success, error? }`
- **`CognitiveLoopPhase`** — `{ name: 'perceive'|'attend'|'think'|'act'|'reflect', durationMs, summary }`
- **`CognitiveLoopState`** — `{ running, paused, totalIterations, failedIterations, averageIterationMs, tickIntervalMs, lastIterationTime, watchdogRecoveries }`
- **`ClusterSyncState`** — `{ distributedMode, localNodeId, isLeader, leaderId, nodes, clusterIteration, lastClusterSync, syncFailures, failoversCompleted }`
- **`GlobalECANState`** — `{ globalAttentionalFocus, nodeContributions, globalAttentionThreshold, lastAggregationTime }`
- **`CollectiveIntelligenceResult`** — `{ id, topic, nodeContributions, collectiveResult, confidence, timestamp }`

---

### `ICognitiveTraceService`

**Decorator**: `'cognitiveTraceService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveTrace.ts`

Records every processed query with its full thinking-phase sequence, exports the session trace as a versioned JSON document for sharing, imports traces back, and replays any traced query by re-emitting its phases through `onDidReplayPhase` for step-by-step visualization.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| getSessionTrace | `(): TracedQuery[]` | Get queries recorded in the current session |
| exportTrace | `(label?: string): string` | Serialize session trace to shareable JSON string |
| importTrace | `(json: string): CognitiveTrace` | Parse and validate a trace JSON |
| getImportedTrace | `(): CognitiveTrace \| undefined` | Get the most recently imported trace |
| replay | `(queryIndex?: number, trace?: CognitiveTrace): TracedQuery \| undefined` | Replay one query, re-emitting phases |
| clear | `(): void` | Clear the recorded session trace |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidReplayPhase | `Event<{ queryIndex: number; phase: ThinkingPhase }>` | A phase re-emitted during replay |
| onDidCompleteReplay | `Event<TracedQuery>` | A replay of a traced query completed |

#### Key Types

- **`TracedQuery`** — `{ query, phases: ThinkingPhase[], response, confidence, complexity, depth, processingTimeMs, completedAt }`
- **`CognitiveTrace`** — `{ formatVersion, label, exportedAt, queries: TracedQuery[] }`

---

### `IAphroditeService`

**Decorator**: `'aphroditeService'`
**File**: `src/sql/workbench/services/zonecog/common/aphrodite.ts`

Full-featured client for the Aphrodite LLM inference engine. Provides streaming completions with token-level timing telemetry, batch inference, text embeddings, LoRA adapter hot-swapping, model fallback chains, A/B testing across model variants, structured output (JSON schema constraints), prompt caching, and speculative decoding configuration.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| initialize | `(config: Partial<AphroditeConfig>): Promise<void>` | Initialize and connect to Aphrodite |
| isConnected | `(): boolean` | Check connection status |
| getConfig | `(): AphroditeConfig` | Get current configuration |
| updateConfig | `(config: Partial<AphroditeConfig>): void` | Update configuration |
| complete | `(request: AphroditeCompletionRequest): Promise<AphroditeCompletionResponse>` | Non-streaming completion |
| streamComplete | `(request: AphroditeCompletionRequest): AsyncIterable<AphroditeStreamToken>` | Streaming completion |
| streamCompleteWithTiming | `(request: AphroditeCompletionRequest): AsyncIterable<AphroditeStreamTokenWithTiming>` | Streaming with per-token timing |
| batchComplete | `(request: AphroditeBatchRequest): Promise<AphroditeBatchResponse>` | Batch inference |
| embed | `(request: AphroditeEmbeddingRequest): Promise<AphroditeEmbeddingResponse>` | Generate text embeddings |
| listModels | `(): Promise<AphroditeModelInfo[]>` | List available models |
| getCurrentModel | `(): Promise<AphroditeModelInfo \| undefined>` | Get current model info |
| switchModel | `(modelId: string): Promise<void>` | Switch to a different model |
| getStats | `(): Promise<AphroditeEngineStats>` | Get engine statistics |
| healthCheck | `(): Promise<boolean>` | Health check |
| cancelRequest | `(requestId: string): void` | Cancel a pending request |
| cancelAllRequests | `(): void` | Cancel all pending requests |
| loadAdapter | `(adapterId: string, adapterPath: string): Promise<AphroditeAdapterInfo>` | Load a LoRA adapter |
| unloadAdapter | `(adapterId: string): Promise<void>` | Unload a LoRA adapter |
| listAdapters | `(): AphroditeAdapterInfo[]` | List known adapters |
| swapAdapter | `(adapterId: string, scale?: number): Promise<void>` | Atomically swap LoRA adapter |
| getTelemetry | `(limit?: number): AphroditeRequestTelemetry[]` | Get per-request telemetry |
| getTelemetrySummary | `(): AphroditeTelemetrySummary` | Get aggregated telemetry |
| getPerformanceMetrics | `(windowSeconds?: number): AphroditePerformanceMetrics` | Get metrics over a time window |
| clearTelemetry | `(): void` | Clear recorded telemetry |
| setFallbackChain | `(modelIds: string[]): void` | Set ordered fallback model list |
| completeWithFallback | `(request: AphroditeCompletionRequest): Promise<AphroditeCompletionResponse>` | Complete with automatic fallback |
| startABTest | `(config: AphroditeABTestConfig): void` | Start an A/B test |
| stopABTest | `(testId: string): void` | Stop an A/B test |
| completeViaABTest | `(testId: string, request: AphroditeCompletionRequest): Promise<AphroditeCompletionResponse>` | Complete routed through A/B test |
| getABTestResults | `(testId: string): AphroditeABTestResult[]` | Get per-variant A/B test results |
| completeStructured | `(request: AphroditeCompletionRequest, outputConfig: StructuredOutputConfig): Promise<AphroditeCompletionResponse>` | Complete with JSON schema constraints |
| getPromptCacheStats | `(): PromptCacheStats` | Get prompt cache statistics |
| clearPromptCache | `(): void` | Clear prompt cache |
| preWarmPromptCache | `(promptPrefix: string): Promise<void>` | Pre-warm cache with a prefix |
| setSpeculativeDecodingConfig | `(config: SpeculativeDecodingConfig): void` | Configure speculative decoding |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidReceiveStreamToken | `Event<AphroditeStreamToken>` | Streaming token received |
| onDidReceiveStreamTokenWithTiming | `Event<AphroditeStreamTokenWithTiming>` | Streaming token with timing telemetry |
| onDidChangeConnectionStatus | `Event<boolean>` | Connection status changed |
| onDidUpdateStats | `Event<AphroditeEngineStats>` | Engine stats updated |
| onDidRecordTelemetry | `Event<AphroditeRequestTelemetry>` | Request telemetry recorded |
| onDidChangeAdapter | `Event<LoRAAdapterInfo \| undefined>` | LoRA adapter loaded/unloaded |
| onDidChangeFallbackState | `Event<ModelFallbackState>` | Model fallback state changed |

#### Key Types

- **`AphroditeConfig`** — `{ baseUrl, apiKey?, model, maxTokens, temperature, topP, topK, frequencyPenalty, presencePenalty, timeoutMs, batchingEnabled, maxBatchSize }`
- **`AphroditeCompletionRequest`** — `{ prompt, systemPrompt?, maxTokens?, temperature?, stopSequences?, stream?, priority?, requestId? }`
- **`AphroditeCompletionResponse`** — `{ text, promptTokens, completionTokens, totalTokens, finishReason, generationTimeMs, model }`
- **`AphroditeStreamToken`** — `{ text, logprob?, tokenId?, finished, finishReason? }`
- **`AphroditeStreamTokenWithTiming`** — extends `AphroditeStreamToken` with `{ tokenIndex, elapsedMs, interTokenLatencyMs, fromSpeculation }`
- **`AphroditeEngineStats`** — `{ requestsPerSecond, tokensPerSecond, activeRequests, queuedRequests, gpuMemoryUsed, gpuMemoryTotal, gpuUtilization, kvCacheSize }`
- **`ModelFallbackConfig`** — `{ primary, fallbacks, retriesBeforeFallback, timeoutBeforeFallbackMs, autoReenablePrimary }`
- **`StructuredOutputConfig`** — `{ jsonSchema, strict, maxRetries }`
- **`SpeculativeDecodingConfig`** — `{ enabled, draftModel, speculationLength, minAcceptanceRate }`

---

### `ILLMProviderService`

**Decorator**: `'llmProviderService'`
**File**: `src/sql/workbench/services/zonecog/common/llmProvider.ts`

Pluggable LLM provider manager. Supports multiple backends (OpenAI-compatible APIs, Aphrodite Engine, local models) with a built-in rule-based fallback. Providers are registered and switched at runtime with circuit breaker protection and exponential backoff retry.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| registerProvider | `(config: LLMProviderConfig): boolean` | Register a new LLM provider |
| unregisterProvider | `(id: string): boolean` | Remove a registered provider |
| getProviders | `(): LLMProviderConfig[]` | Get all registered provider configurations |
| getActiveProvider | `(): LLMProviderConfig` | Get the currently active provider |
| setActiveProvider | `(id: string): boolean` | Switch active provider |
| complete | `(request: LLMCompletionRequest): Promise<LLMCompletionResponse>` | Generate a completion (falls back on error) |
| complete | `(prompt: string): Promise<string>` | Simplified completion from a plain string prompt |
| completeStream | `(request: LLMCompletionRequest, onToken: LLMStreamTokenCallback): Promise<LLMCompletionResponse>` | Streaming completion with per-token callback |
| isExternalProviderActive | `(): boolean` | Check if a non-fallback provider is active |
| getCircuitBreakerStatus | `(providerId: string): { isOpen, failureCount, lastFailureTime }` | Get circuit breaker state |
| resetCircuitBreaker | `(providerId: string): void` | Manually reset a provider's circuit breaker |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeProvider | `Event<LLMProviderConfig>` | Active provider changed |
| onDidChangeAvailability | `Event<{ providerId: string; available: boolean }>` | Provider availability changed |
| onDidCompleteRequest | `Event<LLMRequestTelemetry>` | Request completed with latency/token telemetry |

#### Key Types

- **`LLMProviderConfig`** — `{ id, displayName, baseUrl, model, maxContextLength, apiKey? }`
- **`LLMCompletionRequest`** — `{ systemPrompt, userMessage, thinkingContext?, maxTokens?, temperature? }`
- **`LLMCompletionResponse`** — `{ content, providerId, usage?: { promptTokens, completionTokens, totalTokens }, isFallback }`
- **`APHRODITE_PROVIDER_ID`** — `'aphrodite'` (const, routes through IAphroditeService transport)

---

### `IECANAttentionService`

**Decorator**: `'ecanAttentionService'`
**File**: `src/sql/workbench/services/zonecog/common/ecanAttention.ts`

Economic Attention Network (ECAN) implementing the OpenCog-inspired attention allocation mechanism. Assigns attention values (STI + LTI) to hypergraph nodes, runs spreading activation diffusion along links, collects rent to tax STI each cycle, and maintains an attentional focus boundary.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| setAttentionValue | `(nodeId: string, av: AttentionValue): void` | Set STI/LTI for a node |
| getAttentionValue | `(nodeId: string): AttentionValue` | Get attention value (default sti=0, lti=0) |
| stimulate | `(nodeId: string, stiDelta: number): void` | Add to a node's STI (clamped to [-1, 1]) |
| getAttentionalFocus | `(): string[]` | Get node IDs in attentional focus (STI >= boundary) |
| getTopByAttention | `(n: number): Array<{ nodeId: string; attentionValue: number }>` | Get top N nodes sorted by attention |
| spreadActivation | `(): ECANSpreadEvent` | Run one spreading activation cycle |
| getFocusBoundary | `(): number` | Get current attentional focus boundary |
| setFocusBoundary | `(boundary: number): void` | Set attentional focus boundary |
| getSnapshot | `(): ECANSnapshot` | Get diagnostic snapshot of ECAN state |
| getState | `(): ECANState` | Backward-compatible state summary for UI |
| reset | `(): void` | Reset all attention values and cycle counters |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidSpread | `Event<ECANSpreadEvent>` | Spreading activation cycle completed |
| onDidChangeAttention | `Event<void>` | Tracked attention values changed |
| onDidChangeFocusBoundary | `Event<number>` | Attentional focus boundary changed |

#### Key Types

- **`AttentionValue`** — `{ sti: [-1,1], lti: [0,1] }` — STI determines focus entry; LTI determines rent survival
- **`ECANSnapshot`** — `{ attentionalFocusBoundary, nodesInFocus, totalTrackedNodes, rentCollected, spreadingCycles, timestamp }`
- **`ECANSpreadEvent`** — `{ boosted: string[], decayed: string[], evicted: string[], durationMs }`

---

## Intelligence Layer

### `IPLNReasoningService`

**Decorator**: `'plnReasoningService'`
**File**: `src/sql/workbench/services/zonecog/common/plnReasoning.ts`

Probabilistic Logic Networks (PLN) reasoning service. A lightweight Unified Rule Engine (URE) forward-chainer over the hypergraph store. Attaches PLN-style truth values (strength/confidence) to hypergraph links and derives new links via deduction, inversion, and similarity rules.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| setTruthValue | `(linkId: string, truthValue: TruthValue): void` | Assign or update truth value for a link |
| getTruthValue | `(linkId: string): TruthValue \| undefined` | Get the truth value for a link |
| infer | `(options?: InferenceOptions): InferenceRunResult` | Run forward-chaining inference until convergence or maxIterations |
| getInferredLinks | `(): InferredLink[]` | Get all links inferred this session |
| reset | `(): void` | Clear all inferred links and truth-value assignments |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidInferLink | `Event<InferredLink>` | A new inferred link is derived and persisted |

#### Key Types

- **`TruthValue`** — `{ strength: number; confidence: number }` — both in [0, 1]
- **`InferenceRuleName`** — `'deduction' | 'inversion' | 'similarity'`
- **`InferredLink`** — `{ id, from, to, truthValue, rule, premises }`
- **`InferenceRunResult`** — `{ inferred: InferredLink[], iterations, linksExamined }`
- **`InferenceOptions`** — `{ maxIterations?: number; minConfidence?: number }` — defaults: 3 iterations, 0.05 min confidence

---

### `IDTESNService`

**Decorator**: `'dtesnService'`
**File**: `src/sql/workbench/services/zonecog/common/dtesn.ts`

Deep Tree Echo State Network (DTESN). Hierarchical reservoir computing where each tree level is an Echo State Network layer. Lower layers receive raw input; activations bubble up for deep temporal abstraction. Supports online ridge-regression readout training.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| forward | `(input: number[]): DTESNForwardResult` | Feed input through all layers and produce readout output |
| resetState | `(): void` | Reset all layer states to zero (washout) |
| getState | `(): DTESNState` | Get current full state snapshot |
| getConfig | `(): DTESNConfig` | Get active network configuration |
| recordTrainingSample | `(input: number[], target: number[], label?: string): void` | Record a training sample |
| trainReadout | `(ridgeAlpha?: number): number` | Run online ridge-regression readout training; returns MSE |
| getTrainingBufferSize | `(): number` | Get buffered training sample count |
| clearTrainingBuffer | `(): void` | Clear the training sample buffer |
| getLayerSpectralRadius | `(layer: number): number` | Get spectral radius of a layer's reservoir |
| getDiagnosticSummary | `(): string` | Return a diagnostic summary string |
| persistStateToHypergraph | `(): string` | Persist current state as a hypergraph node; returns node ID |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidTick | `Event<DTESNForwardResult>` | Fired after each forward pass |
| onDidLearn | `Event<{ samplesUsed: number; mse: number }>` | Fired when readout weights are updated |

#### Key Types

- **`DTESNConfig`** — `{ treeDepth, inputDim, outputDim, layers: DTESNLayerConfig[] }`
- **`DTESNLayerConfig`** — `{ reservoirSize, leakRate, spectralRadius, inputScaling, connectivity }`
- **`DTESNState`** — `{ layers: DTESNLayerState[], lastOutput: number[], totalTicks, lastTickTime }`
- **`DTESNForwardResult`** — `{ output: number[], layerStates: DTESNLayerState[], durationMs }`

---

### `IAAROrchestrationService`

**Decorator**: `'aarOrchestrationService'`
**File**: `src/sql/workbench/services/zonecog/common/aarOrchestration.ts`

Agent-Arena-Relation (AAR) orchestration. Cognitive services are wrapped as Agents, the Arena holds shared state, and Relations define permitted communication pathways. Routes tasks along highest-weight relation chains satisfying required capabilities. Supports distributed multi-node orchestration and consensus.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| registerAgent | `(agent: ...): boolean` | Register a cognitive agent in the Arena |
| unregisterAgent | `(agentId: string): boolean` | Unregister an agent |
| getAgent | `(agentId: string): AARAgent \| undefined` | Get an agent by ID |
| getAllAgents | `(): AARAgent[]` | Get all registered agents |
| setAgentActive | `(agentId: string, active: boolean): void` | Set agent active status |
| defineRelation | `(relation: AARRelation): boolean` | Define a relation between two agents |
| removeRelation | `(relationId: string): boolean` | Remove a relation |
| getRelationsFrom | `(agentId: string): AARRelation[]` | Get relations originating from an agent |
| getRelationsTo | `(agentId: string): AARRelation[]` | Get relations targeting an agent |
| orchestrate | `(task: ...): Promise<AARTaskResult>` | Submit a task for orchestration |
| dispatchAction | `(agentId: string, action: AgentAction): Promise<unknown>` | Dispatch a direct action to an agent |
| getActiveTasks | `(): AARActiveTask[]` | Get currently in-flight tasks |
| getArenaState | `(): { ... }` | Get current Arena state summary |
| setSharedContext | `(key: string, value: unknown): void` | Set Arena shared context |
| getSharedContext | `(key: string): unknown` | Get Arena shared context |
| reset | `(): void` | Reset Arena |
| registerRemoteNode | `(node: ...): boolean` | Register a remote cognitive node |
| unregisterRemoteNode | `(nodeId: string): boolean` | Unregister a remote node |
| spawnRemoteAgent | `(request: AgentSpawnRequest): Promise<AgentSpawnResult>` | Spawn an agent on a remote node |
| migrateAgent | `(request: AgentMigrationRequest): Promise<AgentMigrationResult>` | Migrate an agent to another node |
| sendAgentMessage | `(message: ...): Promise<void>` | Send a message to a distributed agent |
| proposeConsensus | `(type, proposal, voters, quorum?, deadlineMs?): Promise<ConsensusProposal>` | Propose a consensus decision |
| voteOnConsensus | `(proposalId: string, agentId: string, vote: boolean): boolean` | Vote on a consensus proposal |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeAgent | `Event<AARAgent>` | Agent registered or state changed |
| onDidChangeRelation | `Event<AARRelation>` | Relation added or removed |
| onDidCompleteTask | `Event<AARTaskResult>` | Task completed |
| onDidChangeRemoteNode | `Event<RemoteCognitiveNode>` | Remote node joined or left |
| onDidMigrateAgent | `Event<AgentMigrationResult>` | Agent migrated |
| onDidResolveConsensus | `Event<ConsensusProposal>` | Consensus resolved |

#### Key Types

- **`AARAgent`** — `{ id, name, role: AARAgentRole, capabilities: string[], active, totalTasksProcessed }`
- **`AARAgentRole`** — `'perceiver' | 'attender' | 'thinker' | 'actor' | 'reflector' | 'orchestrator' | 'custom'`
- **`AARRelation`** — `{ id, sourceAgentId, targetAgentId, relationType: AARRelationType, weight, active }`
- **`AARRelationType`** — `'feeds-into' | 'modulates' | 'requests' | 'responds-to' | 'monitors' | 'inhibits' | 'excites'`
- **`AARTask`** — `{ id, description, payload, requiredCapabilities, priority, deadline? }`
- **`AARTaskResult`** — `{ task, agentPath, output, success, error?, totalDurationMs }`
- **`ConsensusProposal`** — `{ id, proposerId, type, proposal, voters, votes, quorum, deadline, status }`

---

### `ISchemaPerceptionService`

**Decorator**: `'schemaPerceptionService'`
**File**: `src/sql/workbench/services/zonecog/common/schemaPerception.ts`

The "sensory organ" for the Zone-Cog workbench. Perceives database schemas and query executions as sensory inputs for the embodied cognition layer. Handles schema discovery, query observation, pattern recognition, and hypergraph integration.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| perceiveSchema | `(connectionUri: string): Promise<PerceivedSchemaElement[]>` | Discover tables, views, columns, indexes, and relationships |
| getPerceivedElements | `(connectionUri: string): PerceivedSchemaElement[]` | Get all perceived elements for a connection |
| getElement | `(elementId: string): PerceivedSchemaElement \| undefined` | Get a specific element by ID |
| getElementsByType | `(connectionUri: string, elementType: SchemaElementType): PerceivedSchemaElement[]` | Get elements by type |
| searchElements | `(connectionUri: string, pattern: string): PerceivedSchemaElement[]` | Search elements by name pattern |
| observeQuery | `(query: Omit<ObservedQuery, 'id'>): ObservedQuery` | Record a query execution observation |
| getRecentQueries | `(connectionUri: string, limit?: number): ObservedQuery[]` | Get recent observed queries |
| getQueryStatistics | `(connectionUri: string): QueryStatistics` | Get query statistics |
| registerSchemaInHypergraph | `(connectionUri: string): Promise<number>` | Register schema elements as hypergraph nodes |
| getElementSalience | `(elementId: string): number` | Get usage-based salience score |
| clearPerception | `(connectionUri: string): void` | Clear perceived schema |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidPerceiveSchema | `Event<SchemaPerceptionEvent>` | Schema elements perceived |
| onDidObserveQuery | `Event<QueryObservationEvent>` | Query observed |

#### Key Types

- **`SchemaElementType`** — `'database' | 'schema' | 'table' | 'view' | 'column' | 'index' | 'constraint' | 'procedure' | 'function' | 'trigger'`
- **`QueryOperationType`** — `'select' | 'insert' | 'update' | 'delete' | 'create' | 'alter' | 'drop' | 'truncate' | 'other'`

---

### `ISchemaEvolutionService`

**Decorator**: `'schemaEvolutionService'`
**File**: `src/sql/workbench/services/zonecog/common/schemaEvolution.ts`

Keeps per-connection snapshots of perceived schemas, diffs each new perception to detect added/removed/modified elements, and persists changes as `SchemaChange` hypergraph nodes.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| recordSnapshot | `(connectionUri: string, elements: PerceivedSchemaElement[]): SchemaChange[]` | Record a snapshot and diff against previous |
| getChangeHistory | `(connectionUri: string, limit?: number): SchemaChange[]` | Get retained change history |
| getSnapshotInfo | `(connectionUri: string): SchemaSnapshotInfo \| undefined` | Info about the most recent snapshot |
| getTrackedConnections | `(): string[]` | Get connections with tracked snapshots |
| clear | `(connectionUri?: string): void` | Clear snapshots and history |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidDetectSchemaChanges | `Event<SchemaEvolutionEvent>` | Schema changes detected |

#### Key Types

- **`SchemaChange`** — `{ id, changeType, elementId, elementType, qualifiedName, connectionUri, detectedAt, before?, after? }`
- **`SchemaChangeType`** — `'added' | 'removed' | 'modified'`

---

### `IEmbodiedCognitionService`

**Decorator**: `'embodiedCognitionService'`
**File**: `src/sql/workbench/services/zonecog/common/embodiedCognition.ts`

Bridges abstract cognitive processing and the concrete workspace environment. Implements the sensorimotor grounding loop: Perceive (sensory) -> Think (cognitive) -> Act (motor) -> Observe (proprioception). Includes interaction pattern mining over recorded percepts.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| perceive | `(modality: SensoryModality, summary: string, payload: string, salience?: number): SensoryPercept` | Record a sensory percept |
| getRecentPercepts | `(modality?: SensoryModality, limit?: number): SensoryPercept[]` | Get recent percepts |
| detectInteractionPatterns | `(minOccurrences?: number): InteractionPattern[]` | Mine interaction patterns |
| act | `(kind: MotorActionKind, label: string, payload: string, confidence: number, sourcePercepts?: string[]): MotorAction` | Produce a motor action |
| getRecentActions | `(kind?: MotorActionKind, limit?: number): MotorAction[]` | Get recent motor actions |
| getProprioceptiveState | `(): ProprioceptiveState` | Get the proprioceptive (self-model) state |
| setAttentionalFocus | `(focus: string \| null): void` | Set the current attentional focus |
| getEnvironmentSnapshot | `(): EnvironmentSnapshot` | Get a snapshot of the perceived environment |
| reset | `(): void` | Clear all sensory and motor history |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidPerceive | `Event<SensoryPercept>` | New sensory percept captured |
| onDidAct | `Event<MotorAction>` | Motor action produced |
| onDidUpdateProprioception | `Event<ProprioceptiveState>` | Proprioceptive state changed |
| onDidDetectInteractionPattern | `Event<InteractionPattern>` | New interaction pattern recognized |

#### Key Types

- **`SensoryModality`** — `'schema' | 'query' | 'result' | 'file' | 'interaction'`
- **`MotorActionKind`** — `'query_suggestion' | 'schema_recommendation' | 'insight' | 'navigation' | 'alert'`
- **`ProprioceptiveState`** — `{ cognitiveLoad, attentionalFocus, activeSensoryChannels, pendingMotorActions, healthy, lastUpdate }`

---

### `ISensorimotorBindingService`

**Decorator**: `'sensorimotorBindingService'`
**File**: `src/sql/workbench/services/zonecog/common/sensorimotorBinding.ts`

Wires the DTESN to workspace events. Pipeline: SensoryPercept -> TemporalEncoder -> DTESN.forward -> MotorDecoder -> DecodedMotorIntent -> (threshold) -> MotorAction. User feedback on emitted intents converts to labelled training samples for online readout retraining.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| start | `(): boolean` | Start the live binding loop |
| stop | `(): boolean` | Stop the live binding loop |
| encodePercept | `(percept: SensoryPercept): TemporalEncoding` | Encode a sensory percept as a DTESN input vector |
| decodeOutput | `(output: number[]): DecodedMotorIntent` | Decode a DTESN readout vector to a motor intent |
| processPercept | `(percept: SensoryPercept): SensorimotorBindingEvent` | Run one complete sensorimotor cycle |
| provideFeedback | `(perceptId: string, desiredKind: MotorActionKind, reward: number): boolean` | Provide supervision; triggers readout training |
| setConfidenceThreshold | `(threshold: number): void` | Set minimum decoded confidence to emit a motor action |
| getState | `(): SensorimotorBindingState` | Get aggregate binding state |
| reset | `(): void` | Reset all binding statistics |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidBind | `Event<SensorimotorBindingEvent>` | Complete sensorimotor binding cycle |
| onDidTrainFromFeedback | `Event<{ samplesUsed: number; mse: number }>` | Online-learning readout training run |

---

### `ICognitiveProvenanceService`

**Decorator**: `'cognitiveProvenanceService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveProvenance.ts`

Records every cognitive decision in a bounded audit trail. Persists each as a `CognitiveDecision` hypergraph node with `EvidencedBy` links to evidence nodes. Supports transitive provenance chain resolution via breadth-first link walking.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| recordDecision | `(input: DecisionRecordInput): CognitiveDecision` | Record a cognitive decision |
| getDecision | `(id: string): CognitiveDecision \| undefined` | Look up a decision by id |
| getAuditTrail | `(filter?: AuditTrailFilter): CognitiveDecision[]` | Query the audit trail |
| getDecisionCount | `(): number` | Decisions retained in the trail |
| getProvenanceChain | `(decisionId: string, maxDepth?: number): ProvenanceChainEntry[]` | Resolve transitive evidence chain via BFS (default depth 5) |
| clear | `(): void` | Clear the audit trail |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidRecordDecision | `Event<CognitiveDecision>` | Decision recorded |

#### Key Types

- **`CognitiveDecision`** — `{ id, actor, decisionType, summary, rationale?, evidenceNodeIds, inputs, confidence, timestamp }`
- **`ProvenanceChainEntry`** — `{ nodeId, nodeType, content, depth }`

---

## Cognitive Agents

### `ISQLAnalyzerAgent`

**Decorator**: `'sqlAnalyzerAgent'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAgents.ts`

Deep SQL query analysis agent. Parses queries to extract structure (tables, columns, joins, subqueries, aggregations, window functions), estimates complexity, detects performance issues, suggests indexes, and infers semantic intent.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| analyzeQuery | `(query: string): Promise<SQLAnalysisResult>` | Parse and analyze a SQL query |
| explainPlan | `(query: string): Promise<string>` | Explain execution plan in natural language |
| optimizeQuery | `(query: string): Promise<string>` | Generate an optimized version |
| naturalLanguageToSQL | `(description: string, schemaContext?: string): Promise<string>` | Translate natural language to SQL |
| sqlToNaturalLanguage | `(query: string): Promise<string>` | Translate SQL to natural language |

#### Key Types

- **`SQLAnalysisResult`** — `{ queryText, queryType, tablesReferenced, columnsReferenced, joins, subqueries, aggregations, windowFunctions, complexity: 1-10, performanceIssues, suggestedIndexes, semanticIntent }`
- **`SQLPerformanceIssue`** — `{ severity, type, description, location?, suggestedFix? }`
- **`SQLIndexSuggestion`** — `{ tableName, columns, indexType: btree|hash|gin|gist, estimatedImprovement, reasoning }`

---

### `ISchemaReasonerAgent`

**Decorator**: `'schemaReasonerAgent'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAgents.ts`

Schema understanding agent. Analyzes schemas to discover relationships, assess quality, evaluate normalization, and infer domain models.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| analyzeSchema | `(schemaDefinition: string): Promise<SchemaReasoningResult>` | Full schema analysis |
| discoverRelationships | `(tables: string[]): Promise<SchemaRelationship[]>` | Discover relationships via FK inference |
| inferDomainModel | `(schemaDefinition: string): Promise<DomainModelInference>` | Infer domain model |
| suggestImprovements | `(schemaDefinition: string): Promise<SchemaQualityIssue[]>` | Suggest improvements |
| generateDocumentation | `(schemaDefinition: string): Promise<string>` | Generate documentation |
| compareSchemas | `(schema1: string, schema2: string): Promise<string>` | Compare two schemas |

---

### `IPerformanceAdvisorAgent`

**Decorator**: `'performanceAdvisorAgent'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAgents.ts`

Query optimization advisor. Analyzes performance, suggests indexes, identifies anti-patterns, and generates optimization reports.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| analyzePerformance | `(query: string, executionPlan?: string): Promise<SQLPerformanceIssue[]>` | Analyze query performance |
| suggestIndexes | `(queries: string[]): Promise<SQLIndexSuggestion[]>` | Suggest indexes for a workload |
| identifyAntiPatterns | `(query: string): Promise<string[]>` | Identify anti-patterns |
| generateReport | `(queries: string[]): Promise<string>` | Generate optimization report |

---

### `IDataPatternAgent`

**Decorator**: `'dataPatternAgent'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAgents.ts`

Statistical pattern recognition agent. Detects trends, seasonality, clusters, outliers, and correlations.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| detectPatterns | `(data: any[]): Promise<DataPattern[]>` | Detect patterns in data |
| generateSummary | `(data: any[]): Promise<DataSummary>` | Generate statistical summary |
| identifyAnomalies | `(data: any[]): Promise<DataAnomaly[]>` | Identify anomalies |
| suggestDataQualityImprovements | `(data: any[]): Promise<string[]>` | Suggest data quality improvements |

#### Key Types

- **`DataPattern`** — `{ type: trend|seasonality|cluster|outlier|correlation, description, confidence, columns }`
- **`DataAnomaly`** — `{ type: outlier|missing|inconsistent|duplicate, severity, description, affectedRows? }`

---

### `INaturalLanguageAgent`

**Decorator**: `'naturalLanguageAgent'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAgents.ts`

Natural language to SQL translation via LLM with intent classification and entity extraction.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| translateToSQL | `(description: string, schemaContext?: string): Promise<NLTranslationResult>` | Translate natural language to SQL |
| explainSQL | `(query: string): Promise<string>` | Explain SQL in plain language |
| classifyIntent | `(utterance: string): NLIntentClassification` | Classify intent of an utterance |
| extractEntities | `(utterance: string, knownTables?: string[]): NLEntityReference[]` | Extract database entity references |

#### Key Types

- **`NLTranslationResult`** — `{ sql, intent, entities, usedSchemaContext }`
- **`NLIntentClassification`** — `{ intent: data_query|data_mutation|schema_definition|explanation|optimization|other, confidence, signals }`

---

## Storage Services

### `IHypergraphPersistenceService`

**Decorator**: `'hypergraphPersistenceService'`
**File**: `src/sql/workbench/services/zonecog/common/hypergraphPersistence.ts`

Durable storage using IndexedDB (default), RocksDB, or AtomSpace backends. Provides versioned snapshots, auto-save, tiered hot/warm/cold storage with salience-based archival, incremental backup/restore, Neo4j Cypher and AtomSpace Scheme export, and cloud backup integration.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| save | `(label?: string): Promise<HypergraphSnapshot>` | Save hypergraph to durable backend |
| load | `(): Promise<HypergraphSnapshot \| undefined>` | Load the most recent saved hypergraph |
| clearStorage | `(): Promise<void>` | Clear all persisted data |
| listSnapshots | `(): Promise<HypergraphSnapshot[]>` | List all snapshot metadata |
| enableAutoSave | `(intervalMs: number): void` | Enable periodic auto-save |
| disableAutoSave | `(): void` | Disable auto-save |
| getStats | `(): Promise<PersistenceStats>` | Storage diagnostics |
| exportToCypher | `(): string` | Export as Neo4j Cypher script |
| exportToAtomSpaceScheme | `(): string` | Export as OpenCog AtomSpace Scheme |
| archiveLowSalienceNodes | `(threshold?: number): Promise<ArchiveStats>` | Move low-salience nodes to cold tier |
| restoreArchivedNode | `(nodeId: string): Promise<HypergraphNode \| undefined>` | Restore a cold-tier node |
| createBackup | `(sinceTimestamp?: number): Promise<HypergraphBackup>` | Create full or incremental backup |
| importBackup | `(backup: HypergraphBackup): Promise<BackupImportResult>` | Apply a backup |
| setBackend | `(kind: HypergraphPersistenceBackendKind): Promise<void>` | Switch durable backend |
| configureCloudStorage | `(config: CloudStorageConfig \| undefined): void` | Configure cloud backup endpoint |
| uploadBackupToCloud | `(sinceTimestamp?: number, remoteName?: string): Promise<CloudBackupResult>` | Upload backup to cloud |
| downloadBackupFromCloud | `(remotePath: string): Promise<BackupImportResult>` | Download and apply cloud backup |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidSave | `Event<HypergraphSnapshot>` | Save operation completed |
| onDidLoad | `Event<HypergraphSnapshot>` | Load operation completed |
| onDidError | `Event<{ operation: string; message: string }>` | Persistence error |

#### Key Types

- **`HypergraphPersistenceBackendKind`** — `'indexeddb' | 'rocksdb' | 'atomspace'`
- **`HypergraphStorageTier`** — `'hot' | 'warm' | 'cold'`
- **`CloudStorageConfig`** — `{ endpointUrl, authToken?, prefix?, timeoutMs? }`

---

### `IRocksDbPersistenceService`

**Decorator**: `'rocksDbPersistenceService'`
**File**: `src/sql/workbench/services/zonecog/common/rocksDbPersistence.ts`

High-performance RocksDB-backed (WASM) persistence. Organizes data into column families (nodes, links, indices, metadata) with bloom filters, range queries, batch writes, secondary indexes, automatic compaction, and snapshot/backup support.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| initialize | `(config?: Partial<RocksDbConfig>): Promise<void>` | Initialize the database |
| putNode | `(node: HypergraphNode): Promise<void>` | Store a hypergraph node |
| getNode | `(id: string): Promise<HypergraphNode \| undefined>` | Retrieve a node |
| deleteNode | `(id: string): Promise<boolean>` | Delete a node |
| getAllNodes | `(options?: { limit?; offset? }): Promise<HypergraphNode[]>` | Get all nodes with pagination |
| getNodesByType | `(nodeType: string, options?): Promise<HypergraphNode[]>` | Query nodes by type |
| getNodesBySalienceRange | `(min: number, max: number, options?): Promise<HypergraphNode[]>` | Query by salience range |
| putLink | `(link: HypergraphLink): Promise<void>` | Store a link |
| getLinksForNode | `(nodeId: string): Promise<HypergraphLink[]>` | Get all links for a node |
| rangeQuery | `<T>(options: RangeQueryOptions): Promise<RangeQueryResult<T>>` | Execute a range query |
| batchWrite | `(operations: BatchWriteOperation[]): Promise<void>` | Atomic batch write |
| bulkPutNodes | `(nodes: HypergraphNode[]): Promise<{ inserted; updated }>` | Bulk import nodes |
| createIndex | `(definition: IndexDefinition): Promise<void>` | Create a secondary index |
| compact | `(columnFamily?: RocksDbColumnFamily): Promise<void>` | Manual compaction |
| getStats | `(): Promise<RocksDbStats>` | Detailed storage statistics |
| createSnapshot | `(): Promise<string>` | Create consistent read snapshot |
| createBackup | `(backupPath: string): Promise<void>` | Create backup checkpoint |
| restoreFromBackup | `(backupPath: string): Promise<void>` | Restore from backup |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeConnectionState | `Event<boolean>` | Database opened or closed |
| onDidCompleteCompaction | `Event<{ columnFamily?; durationMs }>` | Compaction completed |
| onDidBackupOrRestore | `Event<{ operation; path; success }>` | Backup/restore event |

#### Key Types

- **`RocksDbColumnFamily`** — `'nodes' | 'links' | 'indices' | 'metadata'`
- **`RocksDbConfig`** — `{ dbPath, enableWAL, writeBufferSize, compression: none|snappy|lz4|zstd, enableBloomFilters, ... }`

---

### `IHypergraphSemanticSearchService`

**Decorator**: `'hypergraphSemanticSearchService'`
**File**: `src/sql/workbench/services/zonecog/common/hypergraphSemanticSearch.ts`

Embedding-based semantic search over hypergraph nodes. Uses `IAphroditeService.embed()` when connected, falling back to deterministic local hashing-trick bag-of-words embedding. Supports batch embedding, persistent caching, incremental re-indexing, and PCA dimension reduction.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| indexNode | `(nodeId: string): Promise<boolean>` | Embed and index a single node |
| indexAll | `(nodeTypes?: string[]): Promise<number>` | Embed and index all nodes |
| search | `(query: string, topK?: number, nodeTypes?: string[]): Promise<SemanticSearchResult[]>` | Search by cosine similarity |
| batchEmbed | `(request: BatchEmbeddingRequest): Promise<BatchEmbeddingResult>` | Batch embed multiple nodes |
| getCacheStats | `(): EmbeddingCacheStats` | Embedding cache statistics |
| persistCache | `(): Promise<void>` | Persist cache to IndexedDB |
| setAutoReindex | `(enabled: boolean, batchSize?: number): void` | Enable auto re-indexing |
| reindexStale | `(limit?: number): Promise<number>` | Re-index stale nodes |
| getReducedEmbeddings | `(config: DimensionReductionConfig, nodeIds?: string[]): Promise<ReducedEmbedding[]>` | PCA-reduced embeddings for visualization |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidIndexNode | `Event<string>` | Node (re-)indexed |
| onDidUpdateCache | `Event<EmbeddingCacheStats>` | Embedding cache updated |
| onDidBatchProgress | `Event<{ completed; total }>` | Batch embedding progress |

#### Key Types

- **`SemanticSearchResult`** — `{ node: HypergraphNode, score: [-1, 1] }`
- **`DimensionReductionConfig`** — `{ targetDimensions, method: 'pca', preserveDistances }`

---

## Integration & Collaboration

### `IAtomSpaceBackendService`

**Decorator**: `'atomSpaceBackendService'`
**File**: `src/sql/workbench/services/zonecog/common/atomSpaceBackend.ts`

Native OpenCog Hyperon AtomSpace backend. Content-addressed atom table with AtomSpace identity semantics, PLN truth values, ECAN attention values, BindLink/GetLink pattern matching, and persistent connection to AtomSpace-Rocks storage via Python bridge.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| addNode | `(type: string, name: string, truthValue?: TruthValue): NodeAtom` | Upsert a node atom |
| addLink | `(type: string, outgoing: string[], truthValue?: TruthValue): LinkAtom` | Upsert a link atom |
| getAtom | `(handle: string): Atom \| undefined` | Retrieve an atom by handle |
| getAtomsByType | `(type: string): Atom[]` | All atoms of a type |
| getIncoming | `(handle: string): LinkAtom[]` | All links containing the given handle |
| removeAtom | `(handle: string, recursive?: boolean): boolean` | Remove an atom |
| importFromHypergraph | `(): AtomSpaceImportResult` | Import hypergraph store into atom table |
| exportToHypergraph | `(): AtomSpaceExportResult` | Export atoms back to hypergraph store |
| get | `(query: GetLinkQuery): PatternMatchResult` | GetLink pattern matching |
| bind | `(query: BindLinkQuery): BindResult` | BindLink pattern matching with rewrite |
| connect | `(): Promise<boolean>` | Connect to persistent store |
| streamAtoms | `(pageSize?: number): AsyncIterable<Atom>` | Stream atoms via page fetches |
| persistAll | `(): Promise<AtomSpacePersistResult>` | Persist atom table to backend |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidAddAtom | `Event<Atom>` | Atom added or upserted |
| onDidRemoveAtom | `Event<Atom>` | Atom removed |
| onDidChangeConnectionState | `Event<AtomSpaceConnectionState>` | Connection state changed |
| onDidPersist | `Event<AtomSpacePersistResult>` | Persist completed |

---

### `IAtomSpaceTransportService`

**Decorator**: `'atomSpaceTransportService'`
**File**: `src/sql/workbench/services/zonecog/common/atomSpaceTransport.ts`

Pushes hypergraph store contents to the Python bridge's `/ingest/atoms` endpoint as AtomSpace-shaped atom batches.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| configure | `(config: Partial<AtomSpaceTransportConfig>): void` | Update transport configuration |
| isConnected | `(): boolean` | Whether the bridge is reachable |
| healthCheck | `(): Promise<boolean>` | Probe the bridge |
| syncHypergraph | `(nodes, links): Promise<AtomSpaceSyncResult>` | Push atoms to bridge |
| getSyncHistory | `(): AtomSpaceSyncResult[]` | Sync history for this session |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidSync | `Event<AtomSpaceSyncResult>` | Sync attempt completed |
| onDidChangeConnectionStatus | `Event<boolean>` | Bridge reachability changed |

---

### `IFlareCogService`

**Decorator**: `'flareCogService'`
**File**: `src/sql/workbench/services/zonecog/common/flareCog.ts`

Distributed coordination layer. Enables multiple workbench instances to form a cognitive cluster with peer discovery (mDNS, manual, broadcast), TLS-encrypted WebSocket transport with token-based authentication, and workload partitioning.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| initialize | `(config: Partial<FlareCogConfig>): Promise<void>` | Initialize |
| start | `(): Promise<void>` | Begin listening and join cluster |
| stop | `(): Promise<void>` | Disconnect from peers |
| addPeer | `(address: string): Promise<FlareCogPeer \| undefined>` | Add a peer manually |
| getAllPeers | `(): FlareCogPeer[]` | Get all known peers |
| getOnlinePeers | `(): FlareCogPeer[]` | Get online peers |
| generateToken | `(peerId: string, scopes: FlareCogScope[], expiresInMs?): FlareCogAuthToken` | Generate auth token |
| setPartitionStrategy | `(strategy: WorkloadPartitionStrategy): void` | Set workload partition strategy |
| submitWorkload | `(workload: ...): Promise<WorkloadAssignment>` | Submit workload for distributed processing |
| sendMessage | `(peerId: string, payload: unknown): boolean` | Fire-and-forget message to peer |
| broadcast | `(payload: unknown): void` | Broadcast to all peers |
| request | `(peerId: string, op: string, args?, timeoutMs?): Promise<CognitiveMeshResponsePayload>` | Request/response round-trip |
| registerHandler | `(op: string, handler: CognitiveMeshRequestHandler): IDisposable` | Register inbound request handler |
| getClusterState | `(): FlareCogClusterState` | Get cluster state |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangePeer | `Event<FlareCogPeer>` | Peer joined or left |
| onDidChangeClusterState | `Event<FlareCogClusterState>` | Cluster state changed |
| onDidAssignWorkload | `Event<WorkloadAssignment>` | Workload assigned |
| onDidReceiveMessage | `Event<CognitiveMeshEnvelope>` | Inbound mesh event |

#### Key Types

- **`FlareCogScope`** — `'query:read' | 'query:write' | 'agent:spawn' | 'agent:migrate' | 'loop:sync' | 'attention:global' | 'admin'`
- **`PartitionStrategyType`** — `'round-robin' | 'load-balanced' | 'capability-match' | 'locality' | 'salience-based'`

---

### `IFederatedQueryService`

**Decorator**: `'federatedQueryService'`
**File**: `src/sql/workbench/services/zonecog/common/federatedQuery.ts`

Federated hypergraph queries across BroadcastChannel (same-machine) and WebSocket remote peers (cross-machine). Supports distributed query planning with configurable aggregation and salience propagation.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| startSession | `(): boolean` | Start federating |
| stopSession | `(): void` | Stop federating |
| query | `(filter: FederatedQueryFilter, timeoutMs?): Promise<FederatedQueryResult[]>` | Query local and peer hypergraphs |
| queryMerged | `(filter: FederatedQueryFilter, timeoutMs?): Promise<HypergraphNode[]>` | Flattened, deduplicated, sorted results |
| connectRemotePeer | `(wsUrl: string): Promise<RemotePeerConnection \| undefined>` | Connect to a remote peer |
| planDistributedQuery | `(filter, options?): DistributedQueryPlan` | Plan a distributed query |
| executeDistributedQuery | `(plan: DistributedQueryPlan): Promise<DistributedQueryResult>` | Execute a plan |
| propagateSalience | `(nodeId: string, salienceDelta: number, depth?): void` | Propagate salience to remote peers |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeSessionState | `Event<FederatedQueryState>` | Session state changed |
| onDidCompleteDistributedQuery | `Event<DistributedQueryResult>` | Distributed query completed |
| onDidReceiveSaliencePropagation | `Event<SaliencePropagationRequest>` | Salience propagation received |

#### Key Types

- **`QueryAggregationStrategy`** — `'merge' | 'union' | 'intersect' | 'vote' | 'salience-rank'`
- **`ConflictResolutionStrategy`** — `'highest-salience' | 'most-recent' | 'origin-wins' | 'local-wins' | 'merge-metadata'`

---

### `ICognitiveWorkspaceService`

**Decorator**: `'cognitiveWorkspaceService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveWorkspace.ts`

Manages working memory, episodic memory, and task contexts. Working memory is capacity-limited with relevance-based eviction. Episodic memory stores temporally bounded cognitive events.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| addToWorkingMemory | `(category: string, content: string, relevance?): WorkingMemoryItem` | Add an item; evicts least relevant if at capacity |
| touchWorkingMemory | `(id: string): boolean` | Refresh item relevance |
| getWorkingMemory | `(): WorkingMemoryItem[]` | All items sorted by relevance |
| decayWorkingMemory | `(): void` | Run relevance decay and evict |
| recordEpisode | `(title: string, content: string, relatedNodes?): CognitiveEpisode` | Record a cognitive episode |
| getRecentEpisodes | `(limit?): CognitiveEpisode[]` | Recent episodes |
| searchEpisodes | `(keyword: string): CognitiveEpisode[]` | Search episodes |
| createTask | `(description: string, activate?): TaskContext` | Create a task context |
| setActiveTask | `(taskId: string \| null): boolean` | Switch active task |
| getActiveTask | `(): TaskContext \| null` | Currently active task |
| getSummary | `(): WorkspaceSummary` | Workspace summary |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeWorkingMemory | `Event<WorkingMemoryItem[]>` | Working memory changed |
| onDidRecordEpisode | `Event<CognitiveEpisode>` | Episode recorded |
| onDidChangeActiveTask | `Event<TaskContext \| null>` | Active task changed |

---

### `ICollaborationBackendService`

**Decorator**: `'collaborationBackendService'`
**File**: `src/sql/workbench/services/zonecog/common/collaborationBackend.ts`

Multi-user cognitive workspace collaboration. WebSocket relay transport (BroadcastChannel fallback), presence tracking, operational-transformation convergence, role-based access control, and session-level consensus voting.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| createSession | `(title: string): Promise<CollaborationSession \| undefined>` | Create and join a session |
| joinSession | `(sessionId: string, role?): Promise<CollaborationSession \| undefined>` | Join an existing session |
| leaveSession | `(): void` | Leave the session |
| getParticipants | `(): CollaborationParticipant[]` | All participants |
| setParticipantRole | `(userId: string, role): boolean` | Change a participant's role |
| updateFocus | `(focus: ...): boolean` | Publish cursor/cognitive focus |
| createDocument | `(title: string, content?): CollaborationDocument \| undefined` | Create a shared document |
| applyLocalOperation | `(documentId: string, operation: TextOperation): boolean` | Apply local edit via OT |
| createVote | `(topic: string, options: string[]): CollaborationVote \| undefined` | Open a decision for voting |
| castVote | `(voteId: string, option: string): boolean` | Cast a vote |
| closeVote | `(voteId: string): CollaborationVoteResult \| undefined` | Close and tally |
| recoverSession | `(): Promise<CollaborationSession \| undefined>` | Rejoin most recent session |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeState | `Event<CollaborationState>` | Connection/session/role changed |
| onDidChangeParticipants | `Event<CollaborationParticipant[]>` | Participant joined/left/changed |
| onDidChangeDocument | `Event<CollaborationDocument>` | Shared document changed |
| onDidChangeVote | `Event<CollaborationVote>` | Decision opened/voted/closed |

#### Key Types

- **`CollaborationRole`** — `'owner' | 'editor' | 'commenter' | 'observer'`
- **`CollaborationPermission`** — `'session:manage' | 'document:create' | 'document:edit' | 'annotation:write' | 'presence:share' | 'vote:create' | 'vote:cast'`

---

### `ICollaborativeReasoningService`

**Decorator**: `'collaborativeReasoningService'`
**File**: `src/sql/workbench/services/zonecog/common/collaborativeReasoning.ts`

Shared reasoning stream. While a session is active, every thinking phase is broadcast live to peers and their phases are applied to a unified transcript. Participants can annotate phases and put contested judgements to vote.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| startSession | `(): boolean` | Start collaborating |
| stopSession | `(): void` | Stop collaborating |
| getState | `(): CollaborativeReasoningState` | Current state |
| postAnnotation | `(targetPeerId, targetQuerySeq, targetPhaseName, text): boolean` | Annotate a phase |
| proposeDecision | `(topic: string, options: string[]): CollaborativeDecisionEvent \| undefined` | Propose a decision |
| castDecisionVote | `(decisionId: string, option: string): boolean` | Cast a vote |
| resolveDecision | `(decisionId: string): CollaborationVoteResult \| undefined` | Close a decision |
| getSessionLog | `(): CollaborativeSessionEntry[]` | Unified transcript |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidReceivePhase | `Event<CollaborativePhaseEvent>` | Phase added to transcript |
| onDidReceiveAnnotation | `Event<CollaborativeAnnotation>` | Annotation added |
| onDidChangeSessionState | `Event<CollaborativeReasoningState>` | Session state changed |
| onDidChangeDecision | `Event<CollaborativeDecisionEvent>` | Decision raised or tallied |

---

### `ISharedCognitionService`

**Decorator**: `'sharedCognitionService'`
**File**: `src/sql/workbench/services/zonecog/common/sharedCognition.ts`

Synchronizes hypergraph node and link upserts across workbench windows on the same machine via BroadcastChannel, with echo suppression to prevent re-broadcast loops.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| startSession | `(): boolean` | Start sharing |
| stopSession | `(): void` | Stop sharing |
| getState | `(): SharedCognitionState` | Current session state |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidApplyPeerUpdate | `Event<SharedCognitionUpdate>` | Peer update applied locally |
| onDidChangeSessionState | `Event<SharedCognitionState>` | Session started or stopped |

---

## Advanced Services

### `ICognitiveWorkflowAutomationService`

**Decorator**: `'cognitiveWorkflowAutomationService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveWorkflowAutomation.ts`

Custom cognitive workflows using a YAML/JSON DSL. Workflows consist of ordered steps delegating to named agents/actions with conditional branching, error handling, retries, and timeouts.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| registerWorkflow | `(definition: CognitiveWorkflowDefinition): void` | Register a workflow |
| unregisterWorkflow | `(workflowId: string): void` | Remove a workflow |
| getWorkflows | `(): RegisteredWorkflow[]` | List all workflows |
| setWorkflowEnabled | `(workflowId: string, enabled: boolean): void` | Enable/disable a workflow |
| executeWorkflow | `(workflowId: string, input?): Promise<WorkflowResult>` | Execute a workflow |
| cancelExecution | `(executionId: string): void` | Cancel a running execution |
| getActiveExecutions | `(): WorkflowExecution[]` | Get running executions |
| getExecutionHistory | `(workflowId?, limit?): WorkflowExecution[]` | Past execution history |
| parseWorkflowDefinition | `(content: string, format: 'yaml' \| 'json'): CognitiveWorkflowDefinition` | Parse a workflow definition |
| validateWorkflow | `(definition): { valid: boolean; errors: string[] }` | Validate a workflow |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidStartExecution | `Event<WorkflowExecution>` | Workflow execution started |
| onDidCompleteStep | `Event<{ executionId; stepId; output }>` | Workflow step completed |
| onDidCompleteExecution | `Event<WorkflowResult>` | Workflow execution completed |
| onDidFailExecution | `Event<{ executionId; error: WorkflowError }>` | Workflow execution failed |

#### Key Types

- **`WorkflowTrigger`** — `manual | event | schedule (cron) | schema_change | query_execution`
- **`WorkflowStep`** — Step with agent, action, input (supports `${steps.X.output}` templating), condition, retries, timeout

---

### `ICognitiveAnalyticsService`

**Decorator**: `'cognitiveAnalyticsService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveAnalytics.ts`

Passively observes cognitive subsystems and aggregates performance metrics: query latency histograms, thinking phase durations, ECAN efficiency, working memory utilization, LLM token economics, DTESN convergence, and loop telemetry.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| getSnapshot | `(): CognitiveAnalyticsSnapshot` | Point-in-time snapshot of all metrics |
| getQueryLatencyHistogram | `(): LatencyHistogram` | Query latency histogram |
| getThinkingPhaseStats | `(): ThinkingPhaseStat[]` | Per-phase thinking duration stats |
| getECANEfficiency | `(): ECANEfficiencyMetrics` | ECAN efficiency metrics |
| getWorkingMemoryUtilization | `(): WorkingMemoryUtilization` | Working memory fill ratio |
| getTokenEconomics | `(): LLMTokenEconomics` | LLM token economics |
| getDTESNConvergence | `(): DTESNConvergenceMetrics` | DTESN training convergence |
| getCognitiveLoopMetrics | `(): CognitiveLoopMetrics` | Loop iteration telemetry |
| generateReport | `(): string` | Generate analytics report |
| reset | `(): void` | Reset all metrics |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidUpdateMetrics | `Event<CognitiveAnalyticsSnapshot>` | Any metric updated |

---

### `ICognitiveInsightsService`

**Decorator**: `'cognitiveInsightsService'`
**File**: `src/sql/workbench/services/zonecog/common/cognitiveInsights.ts`

Auto-generated insights from data patterns. Applies LLM-free rule-based heuristics (SELECT *, unfiltered writes, frequently queried tables, wide tables, heavy latency) and surfaces deduplicated insights as `Insight` hypergraph nodes.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| analyzeQuery | `(queryText: string, executionTimeMs?): CognitiveInsight[]` | Analyze a SQL query and generate insights |
| getRecentInsights | `(limit?): CognitiveInsight[]` | Recent insights |
| getInsightCount | `(): number` | Total insights generated |
| clear | `(): void` | Clear all insights |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidGenerateInsight | `Event<CognitiveInsight>` | New insight generated |

#### Key Types

- **`InsightSeverity`** — `'info' | 'suggestion' | 'warning'`
- **`InsightSource`** — `'query-observation' | 'schema-perception' | 'cognitive-processing'`

---

### `IHypergraphVisualizationService`

**Decorator**: `'hypergraphVisualizationService'`
**File**: `src/sql/workbench/services/zonecog/common/hypergraphVisualization.ts`

Shared rendering substrate for all ZoneCog visualizations. Force-directed simulation with layout persistence, node-type color registry, cross-view selection/focus bus, animation channels (pulse/decay/flow/trail) on a single `requestAnimationFrame` clock with viewport culling.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| attachRenderer | `(onFrame: ...): IDisposable` | Attach a renderer to the shared clock |
| getSimNodes | `(): readonly VisualizationSimNode[]` | Current simulation nodes |
| getSimEdges | `(): readonly VisualizationSimEdge[]` | Current simulation edges |
| tick | `(options?): void` | Advance simulation one tick |
| setViewportSize | `(width: number, height: number): void` | Set canvas size |
| setNodeBudget | `(budget: number): void` | Update node budget |
| setPinned | `(nodeId: string, pinned: boolean): void` | Pin/unpin a node |
| moveNode | `(nodeId: string, x: number, y: number): void` | Move a node |
| rebuild | `(): void` | Rebuild simulation from store |
| registerNodeTypeColor | `(nodeType: string, color: string): void` | Register node type color |
| focusNode | `(nodeId: string, source: string): void` | Focus a node across all views |
| scheduleAnimation | `(animation: ...): string` | Schedule an animation effect |
| setLowPowerMode | `(enabled: boolean): void` | Enable/disable continuous animation |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeSimulation | `Event<void>` | Simulation node/edge set changed |
| onDidFocusNode | `Event<VisualizationFocus>` | Node focused |
| onDidScheduleAnimation | `Event<VisualizationAnimation>` | Animation scheduled |
| onDidTickFrame | `Event<number>` | Frame tick (while renderer attached) |

#### Key Types

- **`VisualizationAnimation`** — `{ kind: 'pulse'|'decay'|'flow'|'trail', nodeId?, sourceId?, targetId?, duration, progress }`
- **`VisualizationLayoutOptions`** — `{ centerGravity, repulsion, minDistanceSq, spring, damping }`

---

### `IAutognosisService`

**Decorator**: `'autognosisService'`
**File**: `src/sql/workbench/services/zonecog/common/autognosis.ts`

Meta-cognitive self-monitoring. Synthesizes signals from membrane triad health, embodiment proprioception, and cognitive analytics into a self-assessment with verdict, confidence score, first-person narrative, and detected anomalies.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| performSelfAssessment | `(): SelfAssessment` | Synthesize a fresh self-assessment |
| getLatestAssessment | `(): SelfAssessment \| undefined` | Most recent assessment |
| getAssessmentHistory | `(limit?): SelfAssessment[]` | Assessment history |
| getTrend | `(): AutognosisTrend` | Directional trend in self-confidence |
| reset | `(): void` | Clear assessment history |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidCompleteSelfAssessment | `Event<SelfAssessment>` | Self-assessment completed |

#### Key Types

- **`AutognosisVerdict`** — `'nominal' | 'degraded' | 'critical'`
- **`AutognosisTrend`** — `'improving' | 'stable' | 'degrading'`
- **`SelfAssessment`** — `{ id, timestamp, verdict, selfConfidence: [0,1], narrative, observations, anomalies }`

---

### `IAgiStudioService`

**Decorator**: `'agiStudioService'`
**File**: `src/sql/workbench/services/zonecog/common/agiStudio.ts`

Agent-Zero-style hierarchical autonomous agents. A root agent decomposes goals into subtasks via LLM, delegates to subordinates (up to configurable depth), and synthesizes results. Agents communicate via typed messages and may invoke registered tools.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| startRun | `(goal: string): Promise<StudioRun>` | Start an autonomous run for a goal |
| stopRun | `(runId?): void` | Stop a run |
| getActiveRun | `(): StudioRun \| undefined` | Get the active run |
| getRuns | `(): StudioRun[]` | All runs in this session |
| getAgents | `(runId?): StudioAgent[]` | Agents for a run |
| getMessages | `(runId?): AgentMessage[]` | Messages for a run |
| getToolCalls | `(runId?): AgentToolCall[]` | Tool calls for a run |
| getTools | `(): AgentTool[]` | All registered tools |
| registerTool | `(tool: AgentTool): void` | Register an agent tool |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidChangeRun | `Event<StudioRun>` | Run status changed |
| onDidSpawnAgent | `Event<StudioAgent>` | Subordinate agent spawned |
| onDidSendMessage | `Event<AgentMessage>` | Inter-agent message sent |

#### Key Types

- **`StudioAgent`** — `{ id, name, role, superiorId, subordinateIds, status, depth, systemPrompt, memory }`
- **`AgentMessage`** — `{ kind: 'task-assignment'|'result-report'|'status-update', content }`
- **`StudioRun`** — `{ id, goal, rootAgentId, status: running|completed|failed|stopped, result? }`

---

### `IUserInteractionLearningService`

**Decorator**: `'userInteractionLearningService'`
**File**: `src/sql/workbench/services/zonecog/common/userInteractionLearning.ts`

Records interactions, derives behavioral profiles, mines recurring patterns into hypergraph nodes, and learns cognitive strategies via tabular Q-learning with epsilon-greedy exploration.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| recordInteraction | `(event: ...): void` | Record a user interaction |
| getProfile | `(): BehaviorProfile` | Compute behavioral profile |
| minePatterns | `(): BehaviorPattern[]` | Mine behavior patterns |
| recordOutcome | `(context: string, action: string, reward: number, nextContext?): number` | Q-learning update; returns Q-value |
| deriveReward | `(outcome: OutcomeObservation): number` | Derive reward from outcome |
| recommendAction | `(context: string, candidates: string[], explorationRate?): StrategyRecommendation \| undefined` | Epsilon-greedy action recommendation |
| getQValue | `(context: string, action: string): number` | Learned Q-value for (context, action) |
| reset | `(): void` | Clear interactions, patterns, and Q-values |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidRecordInteraction | `Event<InteractionEvent>` | Interaction recorded |
| onDidUpdatePatterns | `Event<BehaviorPattern[]>` | Pattern mining completed |
| onDidUpdatePolicy | `Event<PolicyUpdate>` | Q-value updated |

#### Key Types

- **`BehaviorProfile`** — `{ totalInteractions, errorRate, frequentActions, activeHours, errorProneContexts, learningVelocity }`
- **`BehaviorPattern`** — `{ nodeId, kind: frequent-action|active-hours|error-prone-context|skill-trend, key, description, confidence, support }`

---

### `IHyperonService`

**Decorator**: `'hyperonService'`
**File**: `src/sql/workbench/services/zonecog/common/hyperon.ts`

OpenCog Hyperon MeTTa integration. Embeds a MeTTa interpreter with nondeterministic rewrite rules, grounded arithmetic/comparison/logic operations, and special forms. Supports bidirectional TypeScript-MeTTa binding and native PLN deduction execution.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| parse | `(source: string): MeTTaAtom[]` | Parse MeTTa source into atoms |
| run | `(source: string): MeTTaRunResult` | Run a MeTTa program |
| addToSpace | `(source: string): number` | Add atoms to persistent space |
| query | `(patternSource: string, templateSource: string): MeTTaAtom[]` | Match pattern and instantiate template |
| resetSpace | `(): void` | Remove all atoms from space |
| getSpaceStats | `(): HyperonSpaceStats` | Atom and rule counts |
| jsToAtom | `(value: unknown): MeTTaAtom` | Convert TypeScript to MeTTa atom |
| atomToJs | `(atom: MeTTaAtom): unknown` | Convert MeTTa atom to TypeScript |
| importHypergraph | `(): number` | Import hypergraph store as MeTTa facts |
| runPLNDeduction | `(options?: MettaPLNOptions): MettaPLNResult` | Execute PLN deduction natively in MeTTa |

#### Events

| Event | Type | Description |
|-------|------|-------------|
| onDidRunProgram | `Event<MeTTaRunResult>` | Program run completed |

#### Key Types

- **`MeTTaAtom`** — Tagged union: `symbol`, `variable`, `grounded` (number/string/boolean), `expression` (ordered children)
- **`MeTTaRunResult`** — `{ results, atomsAdded, stepsConsumed, errors, durationMs }`
- **`MettaPLNResult`** — `{ conclusions, conclusionsExamined, steps, durationMs, errors }`

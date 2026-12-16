---
name: "chenile-architecture"
description: "How the Chenile framework is built: the 11 repositories and their layers, module map, and the runtime internals (ChenileExchange, the chenile-highway interceptor chain, interpolations, body typing, service selection via ServiceSelector, ServiceInvoker binding, JSON service definitions, events), plus polymorphism by configuration and its late-binding failure modes. Use when explaining Chenile architecture or internals, onboarding someone, debugging the request pipeline, or reasoning about where a change belongs."
---

# Chenile architecture and runtime internals

## Layers (11 repositories under chenile-parent)

1. **Build baseline**
   - `chenile-parent`: Maven super-parent and dependency BOM. It defines the Java and Spring Boot versions and every Chenile artifact version.
2. **Core runtime**
   - `chenile-core`. Modules: stm, chenile-base, owiz, chenile-core, chenile-http, cucumber-utils, utils, jpa-utils, multi-datasource-utils, chenile-mcp, chenile-admin-ui.
3. **Application blueprints**
   - `chenile-query-workflow-blueprints`. Modules: query-api, chenile-query-service, chenile-query-controller, query-mcp, workflow-api, workflow-service, workflow-info, workflow-mcp, workflow-utils, cucumber-workflow-utils, stm-generate-puml.
   - `chenile-process-management`. Modules: process-api, chenile-outbox, trigger-api, trigger-service, crontab-api, crontab-service, process-service, process-delegate, the jdbc/q-based/invm starters, process-admin-server, process-ui (see the chenile-process-management skill).
4. **Integration**
   - `chenile-service-registry`
   - `chenile-proxies`
   - `chenile-security`: legacy Keycloak model, plus auth-framework (auth-server / gateway / resource-server starters).
   - `chenile-messaging`: pub-sub, mqtt, kafka, azure, jvm-pub-sub, cloud-edge-switch.
5. **Support**
   - `chenile-bdd`: it-cucumber-utils, it-cucumber-sec-utils.
   - `chenile-others`: filewatch, scheduler, cache, config-maven-plugin.
   - `cconfig`: chenile-config, cconfig-db.

Size (2026-10-03): about 33.1K lines of production Java and 20.8K lines of tests, in 74 Maven modules. chenile-core holds about 39% of the production code. There are 791 framework tests.

Query and workflow blueprints build **on** the core; they don't duplicate it. Integration repos are small because they plug into the same pipeline.

## Runtime: one pipeline for every entry point

HTTP, events, proxies, scheduler, file-watch and MCP all create a **`ChenileExchange`** and run it through `ChenileEntryPoint`, which executes the Owiz flow `chenile-highway`. That flow is defined in `chenile-core/src/main/resources/org/chenile/core/chenile-core.xml` and loaded via `chenile.interceptors.path`.

**The exchange** is bidirectional:
- Incoming: `headers`, `multiPartMap`, `locale`, `body`.
- Routing: `serviceDefinition`, `operationDefinition`, `bodyType`.
- Invocation: `serviceReference`, `method`, `apiInvocation`.
- Outgoing: `response`, `exception`, `httpResponseStatusCode`, `responseMessages`.

Exchanges are created by `HttpEntryPoint` (path variables go into headers) or by `ChenileExchangeBuilder` (programmatic, with a `HeaderCopier`).

**Chain order:**

1. `logOutput`
2. `genericResponseBuilder`
3. `exceptionHandlerInterpolation`
4. `validateCopyHeaders`
5. `preProcessorsInterpolation`
6. `transformationClassSelector`
7. `transformer`
8. `constructServiceReference`
9. `postProcessorsInterpolation`
10. `operationSpecificProcessorsInterpolation`
11. `serviceSpecificProcessorsInterpolation`
12. `serviceInvoker`

How the chain is built and behaves:
- Owiz maps a kebab-case tag to a camelCase Spring bean, falling back to instantiating a class of that name. Nesting means attachment; in a `Chain`, the attachment order is the execution order.
- **Interpolations** expand at runtime into commands taken from:
  - `chenile.exception.handler`
  - `chenile.pre.processors` / `chenile.post.processors` (deployable-wide)
  - the operation's or service's `interceptorComponentNames` / `@InterceptedBy`
- Interceptors extend `BaseChenileInterceptor`: `doPreProcessing`, then continue the chain, capture exceptions, and `doPostProcessing` in `finally`. So the XML is a **nested call stack**; the response builder sits near the top so it can wrap everything.
- `validateCopyHeaders` ensures a request id exists, copies `x-…` headers into `ContextContainer`, and **rejects incoming `x-p-…`** (protected internal headers).
- `constructServiceReference` picks the implementation bean, in this precedence: **mock** mode (`x-chenile-mock-mode: true` or a mock exchange) › **trajectory** override (`x-chenile-trajectory-id`) › the service's optional **`ServiceSelector`** › the default `serviceName` bean. See *Service selection* below.

**Body typing:**
- The default body type is the operation's `input` class.
- Selectors are configured with `bodyTypeSelectorComponentNames` (JSON) or `@BodyTypeSelector` (annotation); both end up in `OperationDefinition.bodyTypeSelector`.
- `SubclassBodyTypeSelector` + `SubclassRegistry` pick a subclass using a top-level `"type"` discriminator (bad discriminator → 400 `PAYLOAD_CANNOT_BE_PARSED`).
- `Transformer` deserializes string bodies; failure is a bad request.

**ServiceInvoker binding:** each `ParamDefinition` has a type:
- `BODY`: the typed body.
- `HEADER`: one header.
- `HEADERS`: the whole header map.
- `MULTI_PART`: one uploaded file.

`paramType` is the public, possibly generic type (MCP reads it); `paramClass` is the legacy raw class used for method matching. This keeps services domain-shaped.

**Response:** `GenericResponse` JSON has these top-level fields: `success`, `code` (a string), `subErrorCode`, `description`, `severity`, `errors[]`, `payload`. Warnings are `@JsonIgnore`.

**JSON service definitions:**
- Found through `chenile.service.json.package`.
- Top-level fields: `name` (implementation bean), `id` (logical id), `serviceSelector` (optional, 2.1.35), `mockName`, `healthCheckerName`, `interceptorComponentNames`, `operations[]`.
- Operation fields: `name`, `url` and/or `urls` (ordered aliases; `getUrl()` stays the canonical one), `httpMethod`, `produces`/`consumes`, `input`, `output`, `interceptorComponentNames`, `bodyTypeSelectorComponentNames`, `eventSubscribedTo`, `params`.
- Each operation is validated against a real Java method at startup.

**Events:**
- Definitions come from `chenile.event.json.package` (`{"id","topic","type"}`).
- Subscriptions use `eventSubscribedTo` or `@EventsSubscribedTo`.
- `ChenileEventSubscribersInitializer` fails startup on a payload-type mismatch.
- `EventProcessor.handleEvent(id, payload, headers)` creates an exchange per subscriber and runs the same chain. So messaging, the scheduler, process triggers and so on inherit every policy.

**Annotation services (2.1.31):**
- `@ChenileController` (now in chenile-core) plus `@ChenileOperation` and `@ChenileBody` create transport-neutral services that need no chenile-http.
- `HttpAnnotationChenileServiceInitializer` adds the MVC routes.
- `SpringMvcMappingProducer` requires exactly one HTTP verb per operation but accepts several paths: every alias is registered against the same handler and `OperationDefinition`, so interceptors, invocation and event subscriptions are shared.
- `registerInServiceRegistry=false` skips registry publication for one service; `chenile.service.registry.read-only=true` makes a whole deployable a consumer only.
- `CANNOT_INVOKE_TARGET` (E509) now names the operation and the exception type.

**Service selection (2.1.35, chenile-core):**
- `@ChenileController(serviceSelector = "<bean>")` or JSON `"serviceSelector": "<bean>"` names a Spring bean implementing `org.chenile.core.service.ServiceSelector`:
  `String selectServiceReferenceName(ChenileExchange exchange, ChenileServiceDefinition sd)`.
- It runs per invocation inside `constructServiceReference`. A returned bean name replaces the default implementation for that call (`exchange.serviceReferenceId` becomes that name); `null` keeps the configured `serviceName` bean.
- Precedence: mock › trajectory › selector › default. A trajectory override therefore still wins over a selector.
- The selector bean is resolved at startup (`AbstractServiceInitializer.configureServiceSelector`); a bean that is not a `ServiceSelector` fails startup with `NOT_INSTANCE_SERVICE_SELECTOR` (E525). Stored on `ChenileServiceDefinition` as `serviceSelector` (name) and `serviceSelectorComponent` (`@JsonIgnore`).
- The *selected* bean is looked up and its method resolved **per request** (`MethodUtils.computeMethod` by operation name and params) — unlike the default bean, it is not validated at startup. A missing bean fails with `NOT_CONFIGURED_IN_SPRING`, a missing method with `UNKNOWN_METHOD`, on that request.
- Pair it with a `@BodyTypeSelector` when the selected implementations take different body types.
- First consumer: process management's typed work listener (`processWorkServiceSelector` routes to `<processType>Executor|Splitter|Aggregator`).
- Docs: `chenile-core/docs/chenile-annotations.md`, `service-definition-json.md`, `trajectories.md`.

## Polymorphism by configuration (concept: chenile.org/concepts/16-polymorphism/)

Chenile decides *which code runs* per request, from data. The mechanisms, by what varies:
- **Implementation:** mock › trajectory (`@ConditionalOnTrajectory(id, service)` overrides a *Chenile service* bean only — registered at startup by `TrajectoryPostprocessor` / `AnnotationTrajectoryInitializer`) › `ServiceSelector` › default.
- **Location:** `ProxyTypeRouter` — `LOCAL`, `REMOTE`, or `COMPUTE_DYNAMICALLY` (local when the target's monolith name equals this one).
- **Input type:** `@BodyTypeSelector`; `SubclassBodyTypeSelector`; `StmBodyTypeSelector` (per workflow event: second param of the resolved action's `transitionTo`, else event `bodyType` metadata).
- **Workflow logic:** `STMTransitionActionResolver` (workflow-service). Bean name = `[ctx] + prefix + [EntitySimpleName] + Capitalize(eventOrState) + [Action|AutoState|PostSaveHook if useSuffix]`. Extra "other prefixes" are header keys read as `x-<key>`; their value + `Capitalize(prefix)` is tried first (multi-tenant sample passes `chenile-tenant-id` → `acmeVehicleCreate` before `vehicleCreate`). Trajectory-specific STM beans are **opt-in**: pass `chenile-trajectory-id` the same way — there is no other trajectory code in the workflow modules. Entity-qualified names are tried before plain ones.
- **Agent view:** `@ChenilePolymorph("bean")` + `ChenilePolymorphProvider.getVariants(...)` publishes one operation as several MCP tools; `ProcessIdPolymorph` (workflow-mcp) makes one tool per workflow event (`<prefix>_<event>`, event fixed, typed payload).
- **Values:** cconfig per-tenant/per-trajectory overrides; workflow enablement.

## Trajectories in depth (concept: chenile.org/concepts/14-trajectories/)

- **The header:** `x-chenile-trajectory-id` (`HeaderUtils.TRAJECTORY_ID`). Copied with every `x-` header into `ContextContainer` by `validateCopyHeaders`; readable by every interceptor (`contextContainer.getTrajectory()`).
- **Choosing it:** the caller, or a pre-processor (`chenile.pre.processors`, runs after header copy and before `constructServiceReference`). A mapper must set **both** the exchange header (`HeaderUtils.setTrajectoryId(exchange.getHeaders(), t)`, read by `ConstructServiceReference`) and the context (`contextContainer.setTrajectory(t)`, read by cconfig and STM resolvers). `RegionToTrajectoryConverter` (utils) does this from `x-chenile-region-id` (fixed in 2.1.37: it used to write `chenile-trajectory-id` and read `x-region`, so it never worked; constructor now takes `ContextContainer`). Not in the pipeline unless listed as a pre-processor.
- **Service variants:** `@ConditionalOnTrajectory(id, service)` / `@ConditionalHealthCheckOnTrajectory` beans, or trajectory JSON via `chenile.trajectory.json.package`. Keyed by Chenile service id; each service's jar declares its own variants.
- **Configuration:** cconfig reads tenant and trajectory via `ContextContainer.getHeader("chenile-…")` (which prefixes `x-`). Classpath layers, lowest to highest: `<base>/<res>`, `<base>/<tenant>/<res>`, `<base>/<trajectory>/<res>`, `<base>/<tenant>/<trajectory>/<res>`; JSON deep-merges, properties override. DB rows carry `trajectoryId` and `customAttribute`. Retriever chain (`cconfig-orch.xml`, later wins): JSON, DB, properties, message bundles, environment (`<tenant>_<module>_<key>`). DB rows are applied least to most specific (global, tenant, trajectory, both; fixed 2.1.37, it used to sort by column value) and a row saved without tenant/trajectory is stored as `__GLOBAL__`. Cache: `MemoryCache` per module + tenant + trajectory, TTL `chenile.config.cache-duration` (PT5M); `POST /cconfig` does not invalidate it.
- **Health checks:** `GET /health-check/{service}` reads `x-chenile-trajectory-id` (2.1.37; it read `chenile-trajectory-id` before) and uses a trajectory's `newHealthCheckerReferenceId` if set.
- **Propagation:** remote proxies forward `x-` headers; local proxies keep the context; process work messages carry `x-` headers; MCP Streamable HTTP copies `x-` and `Authorization` headers into tool calls.
- **Workflows:** opt-in prefix key `chenile-trajectory-id` on `STMTransitionActionResolver`.
- An unknown trajectory id silently falls through to the main path.

## The durable outbox (concept: chenile.org/concepts/20-outbox/)

`chenile-outbox` (in chenile-process-management, package `org.chenile.orchestrator.process.outbox`) is a core component: process transitions and trigger acceptance both use it. Consequence rows are inserted in the same local transaction as the state change (`INSERT … ON CONFLICT DO NOTHING` on a unique idempotency key), so no XA. `OutboxDispatcher` replicas poll (1000 ms) and claim with `SELECT … FOR UPDATE SKIP LOCKED`, a claim token and a lease (300 s); `handleAndComplete` re-locks, validates the token, installs the row's tenant and `executionHeaders`, dispatches via `OutboxCommandRegistry` and acknowledges with `UPDATE … WHERE claim_token=?` in the same transaction. `OutboxRetryPolicy`: 1 s doubling to 60 s, 5 attempts, then DEAD and `onDead` (START_WORKER compensates the process); `replayDead(id)` re-queues. Receipts make local effects exactly once; broker publishes stay at least once. JDBC on purpose. Database-per-tenant: `TenantAwareOutboxPoller` drains tenants one by one.

## Persistence and tenancy details

- jpa-utils bases (`BaseJpaEntity`, numeric bases, `AbstractJpaStateEntity`) stamp audit fields in `@PrePersist/@PreUpdate` from `ContextContainer`: `lastModifiedBy`/`lastModifiedTime` every time; `createdBy` and `tenant` only when null (2.1.37; they were rewritten on every update). String ids: `IDGenerator` `<Prefix>-<requestId>-<counter>`; numeric: `@ChenileGeneratedId(strategy)` + `TypedIdGenerationStrategy` bean, or the database.
- multi-datasource-utils: `TenantRoutingDataSource` (pinned `TenantScope` tenant, else context; lenient fallback off). Query side: `QueryTenantResolver` (`query.datasources.<tenant>`, `query.defaultTenantId`, else 400).
- Security, legacy (what JGen generates): the authentication manager is chosen by `x-chenile-tenant-id`, so a token from another realm fails. New auth-framework: the gateway relays `x-tenant-id` and `x-chenile-tenant-id` (2.1.37) from the token's realm; the resource-server starter's `RequestSecurityContextFilter` (bean `chenileRequestSecurityContextFilter`, servlet filter order -90) fills `RequestSecurityContextHolder` and refuses a mismatched relayed tenant with 403 (platform tenant exempt).

## MCP (concept: chenile.org/concepts/21-mcp/)

`@ChenileMCP` (marker on a controller or method) exposes operations; name/description come from `@ChenileOperation(contractName, description)`. `ChenileToolCallback` builds a `ChenileExchange` (caller `x-`/`Authorization` headers copied first, then entry-point headers and tool arguments, so arguments win) and runs `ChenileEntryPoint`: the full pipeline. Result = `GenericResponse` payload; failure = tool error carrying the error response. Polymorphic operations become one tool per variant: workflows `<svc>ProcessById_<event>` (StmBodyTypeSelector), queries `mcpQuerySearch_<query>` (`/mcp/q/{name}`). Tool listings are unfiltered; authorization happens per call. `chenile.mcp.enabled` (default true); header passthrough needs `spring.ai.mcp.server.protocol=STREAMABLE`. JGen's `enableMCP` option exists in bp-service, bp-wfservice and bp-wfcustom.

**Late-binding failure modes** (sort by when a mistake shows up):
- *Loud at startup:* default service bean + operations; the selector bean's type (E525); `@ConditionalOnTrajectory` beans registered.
- *Loud per request:* the selector's chosen bean/method (`NOT_CONFIGURED_IN_SPRING` / `UNKNOWN_METHOD`); a trajectory override's method; a bad subclass discriminator (400); a misrouted process-work message (Kafka retry → `.DLT`).
- *Silent (worst):* an unknown trajectory id falls through to selector/default; `StmBodyTypeSelector` that can't derive a type logs a warning and keeps the operation's input type (fields can be dropped); the STM resolver **swallows lookup exceptions**, a misnamed action runs the resolver's default action — the JGen-generated `DefaultSTMTransitionAction` is a **no-op**, so the transition succeeds and business logic is skipped; a missing post-save hook is skipped (`DefaultPostSaveHook`); a missing auto-state returns `""` (`DefaultAutomaticStateComputation`).

**Mitigations (documented on the concept page):** make fallbacks loud (process management's `ProcessWorkServiceFallback` throws `NO_PROCESS_WORKER_SELECTED`; give `DefaultSTMTransitionAction` a log/metric or throw for events not on an allow-list); close the selector's candidate set (map, not string concatenation); add an `ApplicationReadyEvent` wiring check using `ChenileConfiguration.getServices()`, `ServiceDefinition.getOperations()` and `MethodUtils.computeMethod(Class, OperationDefinition)` (process work: leaf → `<type>Executor`, non-leaf → `<type>Splitter` + `<type>Aggregator`, limited to the queues a worker consumes); validate trajectory/tenant headers at the edge (pre-processor); test every variant (per trajectory, tenant, processType×workerType, event; `/{svc}/info/test-cases`); log/metric `exchange.getServiceReferenceId()` and alert on default-action hits, fallback hits and DLT depth; keep DLTs provisioned for replay.

Framework enhancement ideas (not implemented as of 2026-10-25): an optional candidate-declaring selector interface so chenile-core validates candidates at startup; a strict mode for `STMTransitionActionResolver` that fails or warns when an event resolves to the default; a startup check in process-delegate for worker bean names; an allow-list for trajectory ids.

## Where the long-form docs live

- `chenile-core/docs` (github.com/ajapros/chenile-core): exchange-lifecycle, interceptor-chain, transformation, service-invoker, service-definition-json, events, stm, trajectories, chenile-annotations, chenile-mcp, codebase-overview.
- The `docs` repository: modules overview, architecture-and-release, dependency diagram, repo guides, config guide, registry/proxies guide.
- `chenile-query-workflow-blueprints/docs`: REPO_OVERVIEW, GENERATOR_BLUEPRINT_MAPPING, WORKFLOW_STMCMDS_GUIDE.
- Public versions:
  - https://chenile.org/developer/runtime-internals/
  - https://chenile.org/concepts/16-polymorphism/
  - /developer/workflow-internals/
  - /architecture/
  - /by-the-numbers/

Related skills: chenile-framework-knowledge (API contracts for clients and UIs), chenile-process-management, chenile-query-workflow-blueprints, chenile-jgen.
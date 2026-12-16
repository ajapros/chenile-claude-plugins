---
name: "chenile-query-workflow-blueprints"
description: "Working knowledge of the chenile-query-workflow-blueprints repository: module map, query runtime wiring (SearchRequest/QueryMetadata, mapper/definition files), the query composer (parallel projection-driven composition over OWIZ), the workflow-service stmcmds conventions (STMTransitionActionResolver, BaseTransitionAction, StmBodyTypeSelector, entry actions, post-save hooks, auto-states, secondary actions, StmAuthoritiesBuilder, ProcessIdPolymorph) and how JGen templates map onto these libraries. Use when changing, reviewing or explaining Chenile query, query composer or workflow runtime code or its generator impact."
---

# chenile-query-workflow-blueprints

Repo: github.com/ajapros/chenile-query-workflow-blueprints. The repository also carries its own version of this skill at `skills/chenile-query-workflow-blueprints/SKILL.md`.

## Read first (the smallest doc that answers the question)

- `docs/REPO_OVERVIEW.md`
- `docs/GENERATOR_BLUEPRINT_MAPPING.md`
- `docs/WORKFLOW_STMCMDS_GUIDE.md`
- `docs/AGENT_TRAVERSAL_GUIDE.md`

## Module map

| Module | Contents |
|---|---|
| `query-api` | Query contracts and common processing: `SearchRequest`, `SearchResponse`, `QueryMetadata`, `ColumnMetadata`, `AbstractSearchServiceImpl` |
| `chenile-query-service` | Spring + MyBatis runtime: `QueryConfiguration`, `NamedQueryServiceSpringMybatisImpl` |
| `chenile-query-controller` | HTTP `POST /q/{queryName}` (`QueryController`) |
| `query-mcp` | `POST /mcp/q/{queryName}` |
| `chenile-query-composer` | (2.1.38) Projection-driven parallel composition over OWIZ: `EntityQueryServiceImpl`, `QueryChain`, `QueryPathCommand`, `GenericRTCommand`, `RTCommand`, `SearchContext`. Moved from `chenile-graphql/query-service`, packages unchanged; `EntityQueryService` and `SearchCommand` are in `query-api` |
| `workflow-api` | `StateEntityService`, DTOs (`StateEntityServiceResponse`, `MinimalPayload`) |
| `workflow-service` | Generic STM workflow runtime; the `stmcmds` package |
| `workflow-info` | Introspection support (state diagram, allowed actions, JSON, test cases) |
| `workflow-mcp` | `ProcessIdPolymorph`, so the base runtime has no chenile-mcp dependency |
| `workflow-utils` | CLI, visualization, test-case tooling |
| `cucumber-workflow-utils` | BDD helpers for enablement and activities |
| `stm-generate-puml` | Maven plugin that generates PlantUML from workflow XML |

## Query runtime

- **Wiring:**
  - Mappers and definitions are loaded from `query.mapperFiles` and `query.definitionFiles`.
  - `QueryMetadata` drives what may be filtered and sorted.
  - Column flags are `filterable`, `sortable`, `likeQuery`, `containsQuery` and `betweenQuery`; `columnType` is Text/Number/Date/DateTime/DropDown/CheckBox; there are also `dropDownValues`/`dropDownQuery`, `display`, `customRender` and `group`.
  - Query-level fields are `paginated`, `sortable`, `acls`, `workflowName`, `flowColumn` (default flowId), `stateColumn` (default stateId), `toDoList`, `lateColumn` and `tendingLateColumn`.
- **Workflow actions on rows:** with `workflowName` set, each `ResponseRow { row, allowedActions }` is decorated with the allowed workflow actions for that row's state.
- **Pagination:** paginated queries need an `<id>-count` select and must include `${pagination}`. With the count query off (`query.pagination.count-query-enabled` or the definition's `countQueryEnabled`), the service fetches `numRowsInPage + 1` rows to detect a next page; `countOnly` returns only the count.
- **Request handling order** (`AbstractSearchServiceImpl.enhanceFiltersUsingMetadata`): system filters → to-do-list states (`toDoList` + `workflowName`: `STMActionsInfoProvider.getStatesAllowedForCurrentUser`, sorted by `lateColumn`/`tendingLateColumn`) → client `filters` (only `filterable` columns; like → `%v%`, contains → list, between → pair) → `flexiblePropnames` → `customVariables`.
- **Security fixes (2.1.37, Dec 2026):**
  - `validateSortCriteria` (in `search()`, before enhancement): on a `sortable` query every named `sortCriteria` entry must be a column marked `sortable: true`, else `BadRequestException` `Q724` (`ErrorCodes.INVALID_SORT_COLUMN`). Reason: names are concatenated into `${orderby}` (raw SQL) by `MybatisQueryExecutionProvider.applySort`; before the fix this was SQL injection. Index sorting is numeric and unchecked; sort criteria on a non-sortable query are ignored.
  - `SearchRequest.systemFilters` is `@JsonProperty(access = READ_ONLY)`: never deserialized from a client; set server-side (e.g. `QueryUserFilterInterceptor` adds `authIds` = caller + `AuthUser.reportees`; it is a bean but only runs if listed in `chenile.post.processors`). Client `filters` cannot replace a system filter key, and `customVariables` cannot replace system filter keys or the to-do state column (before the fix `customVariables.authIds` bypassed ReBAC).
  - Tests: `NamedQueryServiceSpringMybatisImplTest` (sort rejection/acceptance, system-filter protection, JSON), a Cucumber scenario in `chenile-query-service` `query.feature` (sort on `phone` → 400). Fixtures, the JGen `mybatisQuery` template and chenile-samples `student-query-service`/`order-query-service` mark their sorted columns sortable.
- **Query acls:** `QueryPolymorph` makes each named query a variant (`querySearch_<name>`) with the tenant definition's `acls` as authorities (`resolveVariant` per request); the legacy security interceptor enforces variant authorities when security is on.
- **Tenancy:** `queryDatasource` is an `AbstractRoutingDataSource` keyed by `QueryTenantResolver` (`x-chenile-tenant-id`, else `query.defaultTenantId`, else 400 `Q723`); `QueryDefinitions` keeps base and per-tenant (`tenantId`) definitions; `JdbcQueryCatalog` (`query.catalog.jdbc.*`, base scope `__base__`) loads definitions and mappers from a database once at startup.
- **Not implemented:** canned reports (`CannedReportStore` is an interface with no implementation) and downloads (`DownloadFormat` model only).
- **Read in order:**
  1. `SearchRequest.java`
  2. `QueryMetadata.java`
  3. `AbstractSearchServiceImpl.java`
  4. `QueryConfiguration.java`
  5. `NamedQueryServiceSpringMybatisImpl.java`
  6. `QueryController.java`

## Query composer (`chenile-query-composer`, 2.1.38)

- **Model:** the caller sends a projection (nested JSON); an OWIZ flow mirrors the response tree. The root element must be `root` (bean `root`, a `QueryChain`). Intermediate nodes are `QueryChain` (an OWIZ `ParallelChain`; each needs `setExecutorService`); leaves are `RTCommand<Filter>` (wraps a Chenile Query `SearchService`) or `GenericRTCommand<Req,Resp>` (a `SearchCommand` or an `executeSearch` override; `searchRequestType()` gives the leaf's request type). Hyphenated tags resolve to camel-case beans (`<tamil-nadu>` → `tamilNadu`); the bean name (or an explicit tag) is the JSON key. A branch missing from the projection is bypassed.
- **Wiring:** no controller, no auto-configuration. The app builds `XmlOrchConfigurator<SearchContext>` + `OrchExecutorImpl`, `new EntityQueryServiceImpl(orchExecutor)`, one bean per node; HTTP exposure is an ordinary `@ChenileController` calling `process("query", …)` (see the module's test `SpringTestConfig`, `query-orch.xml`, `QueryController`).
- **Outcomes:** partial failure → HTTP 206, `success: true`, each failed branch a warning (code 206, provider's sub-error code, `field` = `root.a.b`); all top-level branches failed → error listing every leaf failure; unknown projection key at root → 400 `101`, inside a branch → only that branch fails (206 warning `101`); unconvertible leaf request → `102`. Child-chain all-failed is OWIZ `903`, not re-reported as a warning. `SearchContext` warning methods are synchronized.
- **Edge behaviour (fixed 2026-12-16, 2.1.38):** a leaf returning null leaves its key out, no warning (`appendResponse` skips null). An empty projection `{}` or an empty branch (`"asia": {}`) succeeds: OWIZ `ParallelChain` now returns when every command is bypassed (it used to throw `903`). A child still running at the chain's timeout (default 20 s, `setTimeoutInMillis`, per chain) is cancelled and becomes a `905` warning; `QueryChain.generateTimeoutException` sets `field` to the child's path (it used to escape as `CancellationException` and fail everything with 500). Give nested chains shorter timeouts than their parents so the warning names the slow leaf. `getFullyQualifiedPath` (without root, e.g. ["asia","china"]) is published once complete (volatile, immutable); `GenericRTCommand`'s `ObjectMapper` is an instance field. Tests: owiz `TestParallelChainEdges`; composer REST feature scenarios for null, empty projection, empty branch, timeout (test config gives `asia` a 1 s timeout; `MockFilter` has `returnNull`, `sleepMillis`).
- Docs: module README; chenile.org/developer/query-composer/.

## Workflow runtime: the `stmcmds` system

The flow of one event, `PATCH /{svc}/{id}/{eventID}`:

1. `StmBodyTypeSelector` chooses the payload type. It first reflects on the second type argument of the resolved action's `transitionTo(...)` (resolved with the entity and the context prefixes, so a tenant's own action decides that tenant's type); only if that fails does it use `bodyType` metadata from `<event-information>`. It is also the operation's `ChenilePolymorphProvider`: one variant per event, guarded by that event's acls.
2. The STM runs the transition, starting with `BaseTransitionAction`. It dispatches, in order, to:
   1. a metadata `command` bean;
   2. an `orchExecutor` bean;
   3. `orchestratedCommandsConfiguration` XML;
   4. otherwise the bean found by `STMTransitionActionResolver`.
3. The resolved action is typically an `AbstractSTMTransitionAction<E,P>`.
4. Secondary actions run next: `SecondSTMTransitionAction` beans registered in `MultipleCommandsRegistry` with an order index.
5. `GenericEntryAction` sets state-entry time and SLA fields, stores the entity through `EntityStore`, and calls the `PostSaveHook`. `DefaultPostSaveHook` resolves a state-specific hook by convention.
6. Automatic states chain: `STMImpl.doEndStateChecks` calls `proceed` again whenever the new state is not manual, so one event can pass through several automatic states and the call returns only at a manual or final state. Every state entered runs exit → transition action → set state → entry action, so `GenericEntryAction` stores the entity at each step. Automatic transitions skip the acl check (`isTransitionAuthorized`). Tags from `stm-conf.xml`: `<if condition then else>`, `<switch>`, `<script>` (OGNL, no Java) and `<auto-state>` (a component; with no `componentName` the flow store's default, `DefaultAutomaticStateComputation`, resolves `prefix+Cap(stateId)[+AutoState]`; no bean → empty event).
7. The response is `StateEntityServiceResponse{mutatedEntity, allowedActionsAndMetadata}`. Each entry is `{"allowedAction": …}` plus every `meta-*` attribute on the transition, with the prefix stripped (from `STMActionsInfoProvider`; the `meta-` handling is in `XmlFlowReader.META_PREFIX`).

**Naming convention** (`prefix` = the workflow prefix; with `useSuffix`):

| Bean | With suffix | Without suffix |
|---|---|---|
| Transition action | `prefix+Cap(eventId)+"Action"` (e.g. `issueAssignAction`) | `issueAssign` |
| Post-save hook | `prefix+Cap(stateId)+"PostSaveHook"` | `prefix+Cap(stateId)` |
| Auto-state | `prefix+Cap(stateId)+"AutoState"` | `prefix+Cap(stateId)` |

Context-sensitive prefixes are opt-in: build the resolver with extra keys (`new STMTransitionActionResolver("issue", defaultAction, true, "chenile-tenant-id")`). For each key it reads header `x-<key>` and tries `value + Cap(prefix) + Cap(event) + suffix` first (`acmeIssueResolveAction`), then the base name. Add `chenile-trajectory-id` for per-trajectory overrides. The generated configurations pass no extra keys. Why by name: the states XML stays free of Spring bean names (readable by a business analyst), and a tenant or trajectory overrides one component without touching the XML. `bp-wfservice` builds the resolver without suffixes (`issueResolve`); `bp-wfcustom` turns them on (`issueResolveAction`).

**Why one polymorphic `processById(id, eventID, payload)` instead of a method per event:** it keeps the flow in the XML (a new event needs no endpoint, controller method or client change). The cost is `StmBodyTypeSelector` in the framework.

**Post-save hooks and transactions:** `GenericEntryAction` calls `entityStore.store` then the hook; workflow-service has no `@Transactional` of its own. With no outer transaction, the store's save (e.g. Spring Data `save`) has committed when the hook runs, so the hook cannot undo it (after-effects: notifications, events; make them retryable/idempotent). Wrap the call in one transaction when the hook's work must succeed with the save. Process management's durable outbox is the strong form of the second option.

**Second transition actions:** `SecondSTMTransitionAction(registry, index, eventIds...)` registers itself on `ApplicationReadyEvent` into a shared `MultipleCommandsRegistry` bean (index 0 throws `5002`). `AbstractSTMTransitionAction.doTransition` runs the main `transitionTo`, then `registry.initExecuteChain` runs the second actions in index order, in the same call (same transaction, an exception fails the event). The main action must be constructed with the registry. Use case: another team (e.g. order metrics beside the OMS team) ships its action in its own jar. Example: `workflow-service/src/test/.../test1/ServiceTestConfig.java` (`mfgMultipleCommandsRegistry`).

**Enablement** (`chenile-core/stm` `ConfigBasedEnablementStrategy`, via a `ConfigProvider`, optional prefix): `<Flow>.state.add.<STATE>=` adds a manual state; `<Flow>.<STATE>.transition.add.<event>=<NEWSTATE>` adds a transition; `<Flow>.<STATE>.enabled=false` / `<Flow>.<STATE>.<event>.enabled=false` disable (missing = enabled); `<Flow>.<STATE>.<event>.newStateId=[Flow.]STATE` redirects; `...<event>.meta.<k>=v` and `<Flow>.<STATE>.meta.<k>=v` add metadata. Added parts get `enablement=true` metadata. Properties cannot add actions or automatic states (use an XML overlay). A tenant-aware `ConfigProvider` gives per-tenant flows. `bp-wfcustom`'s `enablement` option wires `ConfigProviderImpl` + the strategy.

**workflow-utils (diagrams and test cases, used by stm-cli and JGen):** `STMPlantUmlSDGenerator` / `STMMermaidGenerator` with `PumlStyler` rules JSON `{"rules":[{"id","expression":"key==value" (matches metadata),"style":{thickness,color,lineStyle,border,stateTextColor,eventTextColor}}]}` (Mermaid needs `id` for its classDef). `STMTestCaseGenerator` + `TestcaseComputationStrategy`: walks forward from the initial state, one test case per path, skips self-transitions and transitions into states already visited on the path (no infinite regress), then `dropAutoStates` folds automatic states into the previous manual step (`allSteps` keeps them). `visualizeTestcasesWithStateDiagram` highlights each case via a style rule `testcase==<id>` plus enablement metadata labels `#n event`. `bp-wfcustom`'s `InitWfcustomBlueprint` calls `CLIHelper.renderTestCasesAsObject` and `features/service.filelist.mustache` writes one Cucumber feature per test case (create, then PATCH each step and assert the state).

Public write-ups: concept https://chenile.org/concepts/18-workflows/ and animation https://chenile.org/how-it-works/workflows/ (source `cheniledocs.github.io/_includes/workflow-schematic.html`, generated by an engine script; also embedded on thefinito.org `#how-it-works`).

**Other classes:**
- `GenericRetrievalStrategy`: loads the entity by id.
- `StmAuthoritiesBuilder`: event → authorities, from `meta-acls`, with a fallback derived from the service and event. Generated controllers reference it as `<svc>EventAuthoritiesSupplier`.
- `ProcessIdPolymorph` (in workflow-mcp): exposes per-event payload variants to MCP.

**`stmcmds` read order:**
1. `STMTransitionActionResolver`
2. `BaseTransitionAction`
3. `AbstractSTMTransitionAction`
4. `StmBodyTypeSelector`
5. `GenericEntryAction`
6. `DefaultPostSaveHook`
7. `DefaultAutomaticStateComputation`

## Conventions to preserve

- Don't break the `STMTransitionActionResolver` naming. Names are part of the contract.
- When changing `StmBodyTypeSelector`, check every `getConfigs()` consumer.
- When changing workflow wiring, check the runtime **and** `chenile-gen/jgen/bp-wfservice` / `bp-wfcustom` (github.com/rajakolluru/chenile-gen) (controllers, configuration, states XML, PlantUML setup).
- When changing query config keys, check the `bp-mybatisQuery` templates.
- Prefer explaining end-to-end flow over describing one class in isolation.

## Verification

```bash
mvn -pl workflow-service -am -DskipTests compile
rg -n "STMTransitionActionResolver|StmBodyTypeSelector|getConfigs\(|query\.mapperFiles|query\.definitionFiles" .
```

The public write-up is https://chenile.org/developer/workflow-internals/.
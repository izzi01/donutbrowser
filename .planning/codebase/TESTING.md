# Testing Patterns

**Analysis Date:** 2026-03-05

## Test Framework

**Runner:**
- Jest (NestJS service) configured in `donut-sync/package.json` and `donut-sync/test/jest-e2e.json`

**Assertion Library:**
- Jest `expect` assertions (`donut-sync/src/app.controller.spec.ts`, `donut-sync/test/sync.e2e-spec.ts`)

**Run Commands:**
```bash
pnpm test                 # Root: runs Rust unit tests + sync e2e harness (package.json)
pnpm test:sync-e2e        # Root: node scripts/sync-test-harness.mjs (package.json)
cd donut-sync && pnpm test        # Jest unit tests (donut-sync/package.json)
cd donut-sync && pnpm test:e2e     # Jest e2e tests (donut-sync/package.json)
cd donut-sync && pnpm test:cov     # Jest coverage (donut-sync/package.json)
```

## Test File Organization

**Location:**
- Unit tests co-located with source in `donut-sync/src` (`donut-sync/src/app.controller.spec.ts`)
- E2E tests in `donut-sync/test` (`donut-sync/test/app.e2e-spec.ts`, `donut-sync/test/sync.e2e-spec.ts`)

**Naming:**
- Unit tests: `*.spec.ts` (`donut-sync/src/app.controller.spec.ts`)
- E2E tests: `*.e2e-spec.ts` (`donut-sync/test/app.e2e-spec.ts`)

**Structure:**
```
donut-sync/
├── src/
│   └── app.controller.spec.ts
└── test/
    ├── app.e2e-spec.ts
    ├── sync.e2e-spec.ts
    └── jest-e2e.json
```

## Test Structure

**Suite Organization:**
```typescript
describe("Feature", () => {
  let app: INestApplication<App>;

  beforeEach(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterEach(async () => {
    await app.close();
  });

  it("does something", () => {
    return request(app.getHttpServer())
      .get("/")
      .expect(200)
      .expect("Donut Sync Service");
  });
});
```
(From `donut-sync/test/app.e2e-spec.ts`)

**Patterns:**
- Setup using `Test.createTestingModule` and `createNestApplication` (`donut-sync/test/app.e2e-spec.ts`)
- Teardown via `app.close()` (`donut-sync/test/app.e2e-spec.ts`)
- Request assertions with Supertest chain (`donut-sync/test/sync.e2e-spec.ts`)

## Mocking

**Framework:** Jest (`donut-sync/src/app.controller.spec.ts`)

**Patterns:**
```typescript
const app: TestingModule = await Test.createTestingModule({
  controllers: [AppController],
  providers: [
    AppService,
    { provide: SyncService, useValue: { checkS3Connectivity: jest.fn().mockResolvedValue(true) } },
  ],
}).compile();
```
(From `donut-sync/src/app.controller.spec.ts`)

**What to Mock:**
- External services injected via providers (e.g., `SyncService`) (`donut-sync/src/app.controller.spec.ts`)

**What NOT to Mock:**
- HTTP layer in e2e tests; use real Nest app + Supertest (`donut-sync/test/app.e2e-spec.ts`)

## Fixtures and Factories

**Test Data:**
```typescript
const TEST_TOKEN = "test-sync-token";
process.env.SYNC_TOKEN = TEST_TOKEN;
```
(From `donut-sync/test/sync.e2e-spec.ts`)

**Location:**
- Inline constants inside test files (`donut-sync/test/sync.e2e-spec.ts`)

## Coverage

**Requirements:** Not enforced in root project; coverage available via Jest script in donut-sync (`donut-sync/package.json`)

**View Coverage:**
```bash
cd donut-sync && pnpm test:cov
```

## Test Types

**Unit Tests:**
- Nest controller unit tests with mocked providers (`donut-sync/src/app.controller.spec.ts`)

**Integration Tests:**
- E2E tests hitting Nest HTTP endpoints via Supertest (`donut-sync/test/app.e2e-spec.ts`, `donut-sync/test/sync.e2e-spec.ts`)

**E2E Tests:**
- Jest + Supertest for HTTP endpoints (`donut-sync/test/sync.e2e-spec.ts`)

## Common Patterns

**Async Testing:**
```typescript
it("should return a presigned download URL", async () => {
  const response = await request(app.getHttpServer())
    .post("/v1/objects/presign-download")
    .set("Authorization", `Bearer ${TEST_TOKEN}`)
    .send({ key: "test/download-key.txt" })
    .expect(200);

  const body = response.body as PresignResponse;
  expect(body.url).toBeDefined();
});
```
(From `donut-sync/test/sync.e2e-spec.ts`)

**Error Testing:**
```typescript
it("should reject requests without authorization header", () => {
  return request(app.getHttpServer())
    .post("/v1/objects/stat")
    .send({ key: "test-key" })
    .expect(401);
});
```
(From `donut-sync/test/sync.e2e-spec.ts`)

---

*Testing analysis: 2026-03-05*

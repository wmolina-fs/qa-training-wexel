# Day 4 — CoverNest API testing

The [sandbox specification](../sandbox/README.md) defines the expected results. The collection uses the documented v7 rates and calculates expected premiums independently of the API. Run it against the local training sandbox.

## Tools and setup

Verified on Node.js `24.23.0`, npm `11.21.3`, curl `8.18.0`, Newman `6.2.3`, and HTML Extra `1.23.1`. Postman Desktop can also run the collection.

Run the commands from the Git root. Use the Git-excluded `.qa-assistant/` directory for tools, environment values, and raw results. Check with `git check-ignore .qa-assistant/tools/day04/package.json` before writing private files there.

```bash
npm install --prefix .qa-assistant/tools/day04 \
  --cache .qa-assistant/tools/npm-cache --registry=https://registry.npmjs.org \
  --save-exact --ignore-scripts --no-audit --no-fund \
  newman@6.2.3 newman-reporter-htmlextra@1.23.1
```

Start the API in a separate terminal and keep it open during the run.

```bash
cd wexel-qa-training-seed/qa-training-wexel/sandbox
node server.js
```

In another terminal, check `GET /health`. Expect HTTP `200` and `{"ok":true,"version":"1.0.0"}`.

```bash
curl --noproxy '*' -i http://localhost:4030/health
```

Restart the sandbox before each complete run to reset data. Run one collection at a time because conversion tests compare the policy list before and after mutations. Stop the sandbox with `Ctrl+C` when finished.

## Postman Desktop

1. Choose **Import** and open [day04-covernest.postman_collection.json](day04-covernest.postman_collection.json).
2. Create and select a local environment. Add `trainingPassword` with the fictional value documented under **Users** in the sandbox specification. Keep it as a local secret. The collection defaults `baseUrl` to `http://localhost:4030`. Set `baseUrl` in the environment only if the local port differs.
3. Disable automatic redirect following. Open the collection runner and run one iteration with all nine folders selected in order. Leave **Keep variable values** off so tokens and IDs stay in the run.
4. Verify **Health Check** returns `200` and **Authentication** logs in all five users. In **Quote Creation and Pricing**, look for the passing `201 quote matches the documented JSON schema` assertion. Compare the passed and failed checks to the recorded Newman run.

Health initializes the run variables. Authentication populates separate tokens for each user. Quote creation captures IDs for conversion and subsequent reads. Conversion records a policy-list baseline and the new policy number. The retry folder compares the complete list after the repeated request. Cancellation uses a separately generated policy. A dependent request skips when its token, generated ID, or other required setup is unavailable. Review any `DAY04 SKIP` messages before interpreting run results.

## Newman

From the Git root, run `mkdir -p .qa-assistant/evidence/day04`. Save the following to `.qa-assistant/evidence/day04/local.postman_environment.json` and replace the placeholder with the documented training password. The collection file has an empty password value.

```json
{
  "name": "CoverNest local execution",
  "values": [
    { "key": "trainingPassword", "value": "REPLACE_WITH_DOCUMENTED_TRAINING_PASSWORD", "enabled": true }
  ]
}
```

Set `NO_PROXY=localhost,127.0.0.1,::1` and `no_proxy` to the same value if your shell uses a proxy. With the sandbox running, execute from the Git root.

```bash
.qa-assistant/tools/day04/node_modules/.bin/newman run \
  wexel-qa-training-seed/qa-training-wexel/postman/day04-covernest.postman_collection.json \
  --environment .qa-assistant/evidence/day04/local.postman_environment.json \
  --ignore-redirects --timeout 90000 --timeout-request 5000 --timeout-script 5000 \
  --reporters cli,json,htmlextra \
  --reporter-json-export .qa-assistant/evidence/day04/newman.json \
  --reporter-htmlextra-export wexel-qa-training-seed/qa-training-wexel/postman/reports/day04-newman-htmlextra.html \
  --reporter-htmlextra-skipSensitiveData \
  --reporter-htmlextra-title 'CoverNest Day 4 API Testing' --color off
```

For a separate verification run, use a new export path to preserve the recorded report. HTML Extra excludes request and response headers and bodies. Keep the raw JSON and local environment private because they can contain training credentials and session tokens.

## Recorded result

On 2026-12-09 at 14:47 Asia/Manila, Newman executed **65 requests** and **161 assertions**. **145 passed, 16 failed, and 0 were skipped**. Exit code was **1**, with zero request transport errors and zero script errors. Health, the quote schema, initial policy conversion, and the owning agent’s cancellation and read-back passed. [HTML Extra report](reports/day04-newman-htmlextra.html)

The failures cover invalid-token status, the customer channel’s T2 v6 pricing, the inclusive coverage maximum, missing ZIP and input type/range validation, CSR and agency write permissions, quote expiry, conversion retry and duplicate policies, a different key on a converted quote, and cancellation of a lapsed policy. The maximum-coverage control accepted `99000` with the other inputs held constant. The same-key retry returned HTTP `201` and a new policy number, and the policy list contained one additional policy.

The documented roles include one customer per seeded agency. Customer isolation scenarios use those two accounts. The specification leaves the successful `PATCH` response code and body open, so the test checks the `2xx` class and verifies the resulting state via `GET`. Detailed records of the contract mismatches are retained with the private test evidence for Day 5 investigation.

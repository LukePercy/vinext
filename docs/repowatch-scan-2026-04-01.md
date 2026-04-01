# Repo Watch scan report

Static risk audit summary for repository scanning.

## Metadata

| Field | Value |
| --- | --- |
| Source | LukePercy/vinext |
| Scan ID | cmngecgbk0019s60178wrfw6q |
| Source type | connected-repository |
| Updated | 4/1/2026, 6:47:49 PM |
| Generated | 4/1/2026, 6:48:29 PM |
| Repository | LukePercy/vinext |

## Executive summary

**Overall score: 59**

Top findings shown in app: 30

Estimated test footprint: 100%

Scan completed. 29 finding(s) across Semgrep, secret detection, and complexity analysis. 1288 files analysed (1087 source, 707 test). Languages detected: JavaScript, TypeScript.

## Section scores

### Code Quality: 95

Structural quality heuristic based on 1288 files (1087 source, 707 test). README: present. Lockfile: present. Dependencies counted from lockfiles: 1163.

**Signals:**

- ✅ README positive
- ✅ Lockfile positive
- ✅ CI config positive
- ✅ Healthy test-to-source ratio

**Score contributions:**

- Baseline: +70
- README present: +5
- Lockfile present: +5
- CI config present: +5
- Test-to-source ratio >= 0.20: +10

### Test Confidence: 90

707 test file(s) found relative to 1087 source file(s) — structural heuristic only.

**Signals:**

- ✅ 707 test files
- ℹ️ 1087 source files
- ✅ Strong test-to-source ratio

**Score contributions:**

- Ratio band >= 0.40: +90

### Security Hygiene: 0

1 potential secret(s) detected alongside 16 static analysis finding(s). Secrets should be rotated immediately if live.

**Signals:**

- ⚠️ 1 potential secret
- ⚠️ 16 static issues
- ⚠️ 5 high-severity issues

**Score contributions:**

- Baseline: +100
- Static findings penalty (16): -109
- Secret findings penalty (1): -20
- Clamp to 0-100 range: +29

### AI-Risk Indicators: 50

AI tooling config detected: .agents/, SKILL.md, AGENTS.md, CLAUDE.md. Score is a directional heuristic — it does not indicate AI authorship with certainty.

**Signals:**

- ⚠️ AI tooling config detected (4)
- ℹ️ Normal structural fragmentation

**Score contributions:**

- Baseline: +20
- AI tooling config files detected (4): +30

### Complexity Risk: 30

Detected 12 complexity hotspot(s). Section score uses top-risk hotspots to prioritize likely scaling bottlenecks.

**Signals:**

- ⚠️ 12 complexity hotspots
- ⚠️ Highest hotspot risk 92

**Score contributions:**

- Baseline: +100
- Nested loop may scale quadratically (risk 92): -20
- Nested loop may scale quadratically (risk 92): -20
- Nested loop may scale quadratically (risk 92): -20
- Additional complexity hotspots (9): -10

## Detailed findings

Prioritised observations and recommended follow-up actions.

### 1. Detected a Generic API Key, potentially exposing access to various services and sensitive operations.

**Category:** Secrets | **Severity:** 🔴 CRITICAL

Potential secret detected (rule: generic-api-key). Review and rotate credentials if this is live.

**Location:** `tests/vite-hmr-websocket.test.ts:32`

### 2. Run Shell Injection (4 locations)

**Category:** Security | **Severity:** 🟠 HIGH

Using variable interpolation `${{...}}` with `github` context data in a `run:` step could allow an attacker to inject their own code into the runner.

**Locations:**

- `.github/workflows/publish.yml:47`
- `.github/workflows/nextjs-tracker.yml:42`
- `.github/workflows/nextjs-tracker.yml:73`
- `.github/workflows/nextjs-tracker.yml:137`

### 3. Insecure Document Method

**Category:** Security | **Severity:** 🟠 HIGH

User controlled data in methods like `innerHTML`, `outerHTML` or `document.write` is an anti-pattern that can lead to XSS vulnerabilities.

**Location:** `packages/vinext/src/shims/script.tsx:159`

### 4. Non-Literal RegExp (6 locations)

**Category:** Security | **Severity:** 🟡 MEDIUM

RegExp() called with variable arguments — potential ReDoS vector if inputs are user-controlled.

**Locations:**

- `packages/vinext/src/shims/head.ts:276`
- `packages/vinext/src/shims/image-config.ts:58`
- `packages/vinext/src/config/config-matchers.ts:341`
- `packages/vinext/src/config/config-matchers.ts:974`
- `packages/vinext/src/routing/file-matcher.ts:51`
- `packages/vinext/src/routing/file-matcher.ts:54`

### 5. React dangerouslySetInnerHTML

**Category:** Security | **Severity:** 🟡 MEDIUM

Detection of dangerouslySetInnerHTML from non-constant definition — potential XSS if input is user-provided.

**Location:** `examples/hackernews/components/comment.jsx:29`

### 6. Unsafe Format Strings (2 locations)

**Category:** Security | **Severity:** 🔵 LOW

String concatenation with non-literal variables in console.log/util.format functions.

**Locations:**

- `packages/vinext/src/server/isr-cache.ts:93`
- `packages/vinext/src/shims/fetch-cache.ts:679`

---

*Repo Watch audit report — Generated: 4/1/2026, 6:48:29 PM*
*Full report available at [repowatch.io](https://repowatch.io)*

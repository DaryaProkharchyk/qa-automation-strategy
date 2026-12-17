# Risk-Based Test Automation Audit & Improvement Strategy

> A real-world QA case study: turning a low-value automated regression suite into an evidence-backed, risk-based improvement roadmap.

**Author:** Darya Prokharchyk  
**Role:** Mid-Level Manual QA Engineer with Automation Experience  
**Tools:** Playwright (TypeScript), Azure DevOps, VS Code, Claude, workflow recording tools  
**Focus:** Coverage analysis · Regression testing · Risk-based prioritisation · Test design · AI-assisted quality engineering

**[Read the complete case study (PDF)](./QA_Automation_Strategy_Case_Study.pdf)** — 10 pages, with a clickable table of contents.

> **Confidentiality:** This case study describes real professional work. Company and product names, internal identifiers, internal links and proprietary implementation details are omitted. Technical illustrations are synthetic.

## 1. Assignment and business problem

The existing automated regression suite contained **over 500 automated tests**. Despite consistently passing pipeline runs, the suite provided very limited practical value and failed to detect numerous functional and regression issues.

Recurring complaints about automation effectiveness and reliability meant that manual QA engineers still had to execute the entire regression checklist manually, duplicating testing effort and limiting confidence in automated results.

The assignment was to assess the existing suite, identify meaningful coverage gaps and develop a risk-based improvement strategy. My responsibility was to combine manual regression knowledge, historical defects and the automation implementation to determine what should be improved, added or deferred.

## 2. Assessment of the existing suite

Playwright specifications, fixtures and page objects were reviewed alongside manual regression cases.

| Coverage level | Interpretation |
|---|---|
| Strong | Established scenarios and meaningful checks, including authentication and selected bulk operations. |
| Shallow | Functional checks exist, but final outcomes or persistence require stronger validation. |
| Navigation-only | Page access is checked without validating the business function. |
| Missing | Cross-component journeys and interactions between roles, permissions and settings lack systematic coverage. |

### Evidence-driven prioritisation

- Reviewed development and support defects over a **180-day window**, extended for access-related topics.
- Grouped recurring defects by functional area and compared them with existing assertions and manual cases.
- Prioritised gaps according to business impact, regression likelihood, manual effort and implementation dependencies.

## 3. Initial roadmap and revised decisions

| Priority | Initial scope |
|---|---|
| P0 — Critical | Access isolation, complete submission lifecycle and mandatory multi-step learning workflows. |
| P1 — High | Configurable data, record lifecycle, grids and exports, delegated workflows and cross-interface consistency. |
| P2 — Additional | Account management, report configuration, settings persistence and overlapping checks. |

**Access isolation:** The initial proposal included a broad access matrix. A longer defect review and team discussion identified design dependencies, so the full matrix was deferred pending clarification. Existing single-context checks remained smoke coverage, not proof of isolation.

**Permissions:** My recommendation was to target new functionality rather than automate a large combination matrix before unused or ineffective permissions were clarified.

These were planning decisions, not evidence that access risks were resolved. The priorities describe the initial proposal, not the final status of every backlog item.

## 4. From investigation to handover

| Stage | Work undertaken |
|---|---|
| Week 1 — Baseline | Reviewed recurring defects and coverage gaps; created or expanded manual cases and recorded workflows. |
| Week 2 — Functional coverage | Expanded account, role, learning and delegated record-management scenarios; reviewed access priorities and dependencies. |
| Week 3 — Implementation planning | Expanded reporting scenarios, prioritised automation stories, designed phased duplicate-detection coverage and identified overlapping profile checks. |

The handover included business purpose, preconditions, test data, implementation boundaries, reuse guidance, steps and expected outcomes, supported by manual cases and workflow recordings.

## 5. Technical deep dive: duplicate detection

The proposed strategy replaced reliance on pre-existing records with controlled test data and predictable matching conditions.

1. Validate a single matching key and a combined-name key, including matching and non-matching records and validation-setting behaviour.
2. Extend coverage to other entry points and configuration-dependent workflows.
3. Cover bulk input and detection results once reusable helpers are stable.

| Scenario | Expected result |
|---|---|
| Selected key matches; other values differ | Duplicate behaviour according to the agreed rule. |
| Selected key differs; other values match | No duplicate under the isolated key rule. |
| Only a non-key field matches | No duplicate under the isolated key rule. |
| Case or whitespace varies | Confirm expected normalisation with product before asserting. |

The proposed design included configuration fixtures that restore original settings even after failure, unique run identifiers, controlled data helpers and serial execution or a dedicated context for shared configuration. Parameterisation was recommended only for equivalent flows and outcomes to avoid a combinatorial explosion.

This was proposed coverage, not completed implementation.

## 6. From a passing check to a meaningful assertion

A successful UI notification does not prove that the intended records changed or that unrelated records remained unchanged.

### Weak assertion

```ts
test('bulk update', async ({ page }) => {
  await selectRecords(page, 3);
  await updateStatus(page, 'Approved');
  await expect(page.getByText('Update successful')).toBeVisible();
});
```

### Stronger assertion

```ts
test('bulk update outcomes', async ({ page, request }) => {
  const data = await createIsolatedRecords(request);
  try {
    await selectRecordsById(page, data.selected);
    await updateStatus(page, 'Approved');
    for (const id of data.selected) {
      await expect.poll(async () =>
        (await getRecord(request, id)).status
      ).toBe('Approved');
    }
    expect((await getRecord(request, data.control)).status)
      .toBe('Draft');
  } finally {
    await deleteRecords(request, data.all);
  }
});
```

The stronger design uses isolated data, verifies persisted outcomes for every selected record, includes a negative control and attempts cleanup even if an assertion fails.

*Both examples are synthetic TypeScript/Playwright pseudocode. Helpers are placeholders; the snippets are not runnable as supplied and are not employer source code.*

## 7. Representative improvements and AI collaboration

| Area | Proposed shift in validation |
|---|---|
| Configurable data and reporting | Verify downstream visibility, saved configuration, export columns and actual values. |
| Record lifecycle and bulk actions | Validate filters, empty results, rejected input, cloning and persisted outcomes. |
| Account and access | Compare matching and non-matching restrictions; validate role switching and unlinking. |
| End-to-end journeys | Create, update and cancel a submission; verify profile persistence. |
| Multi-step workflows | Connect configuration to completion; validate scoring, failed attempts, retakes and progress. |

### AI assistance and professional ownership

Claude, integrated into VS Code, supported codebase exploration, test inventory, defect-theme synthesis and backlog drafting. Responsibility for validation and strategic decisions remained with me.

| AI assistance | My responsibility |
|---|---|
| Map test structure and reuse points | Interpret findings against product behaviour. |
| Group defect themes | Choose priorities and deferrals. |
| Draft planning material | Validate scenarios and define acceptance criteria. |

## 8. Deliverables, boundaries and next steps

### Delivered

- Structured coverage inventory and risk-based roadmap backed by historical defects.
- New and expanded manual regression cases with workflow recordings.
- Prioritised automation backlog with acceptance criteria, test-data requirements and reuse guidance.
- **Two targeted automated checks recorded as implemented:** bulk status updates and preservation of configuration during record cloning.

### Delivery boundaries

Most proposed scenarios were prepared for future automation. No product code was changed as part of the planning work. Broader access and permission coverage remained subject to scope and design decisions. **No quantitative improvement is claimed.**

### Proposed measures of success

| Metric | Purpose |
|---|---|
| Defect escape rate by area | Compare before and after implementation. |
| P0/P1 outcome-level coverage | Track meaningful assertions rather than test count. |
| Manual regression hours per release | Measure effort savings. |
| Flaky-test rate | Monitor suite reliability. |

### Lessons learned

Manual product knowledge is an asset in automation design. Assertion quality matters more than test count alone. Deferring work with documented reasoning is a valid engineering decision.

---

## Repository contents

| File | Description |
|---|---|
| `README.md` | Technical overview of the case study. |
| [QA_Automation_Strategy_Case_Study.pdf](./QA_Automation_Strategy_Case_Study.pdf) | Complete professional case study, including detailed strategy and technical examples. |

**Darya Prokharchyk — QA Engineering Portfolio**

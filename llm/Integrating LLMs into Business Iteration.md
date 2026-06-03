# Integrating LLMs into Business Iteration: A Declarative Pipeline for Chart and Table Generation

## Abstract

LLM, by its probabilistic and non-deterministic nature, is not inherently suited to workflow tasks that require deterministic execution. Yet its flexibility in language understanding and reasoning often leads to deployment as a standalone assistant outside the core system. This bolt-on pattern has a structural limitation: once decoupled from business workflows, it cannot participate in real iteration loops and therefore tends to remain a nice-to-have rather than a capability that is continuously adopted and improved.

This document presents an engineering case study based on the chart-generation capability of a data visualization platform, showing how an LLM was introduced through a small but real point of business friction and embedded directly into the operational workflow.

The main contributions of this work are as follows:

1. **An end-to-end case study of LLM integration into business iteration**: using a real financial dataset, this work presents three complete execution flows from user intent to chart/table rendering, covering both chart and table output formats.

2. **A declarative transform pipeline architecture**: by separating responsibilities so that the LLM declares structure while the pipeline performs computation, the design confines LLM uncertainty to the structural declaration layer, preserves deterministic numerical processing, and effectively avoids arithmetic hallucinations.

3. **An embedded AI integration model**: in contrast to bolt-on AI, this work argues for embedding the LLM directly into existing operational workflows rather than placing it alongside them, and shows its advantages in sustained user adoption and deeper business integration.

4. **A practical framework for identifying AI opportunities in existing systems**: this work summarizes three signals that indicate good LLM application scenarios and two common pitfalls, providing an evaluation method that can be used directly in design reviews.

---

## I. How the Problem Emerged

### Current Business Context

Our data visualization platform (Figure 1) allows users to generate charts and data tables from datasets. It provides a UI-based configuration panel where users can choose chart types, configure field mappings, and define filter conditions.

---

---

> **[FIGURE 1 SSDR report-visualization]**

However, this model has a structural tension: **user demands for data presentation are diverse and dynamic, while UI configuration capabilities are static and limited.**

Whenever users request a new presentation pattern—such as "I want weekly aggregation," or "I only want the Top 5 for a specific region"—and that pattern is not supported by the existing configuration options, the workflow becomes: 1) Submit a requirement 2) Implement the feature 3) Test and release it 4) Only then can the user use it. This cycle may take anywhere from several days to several weeks.

With LLM integration, the system can flexibly generate options for different chart and table outputs: **users are no longer constrained by the options exposed in the current UI; instead, they describe what they want to see, and the platform determines how to render it.** This implementation can use all chart types supported by the Highcharts library (**40+ types**), while the current UI exposes only seven of them — a deliberate simplification to keep the configuration panel manageable for non-technical users. One of the core values of the LLM is precisely to **expand the UI's static set of seven types into a natural-language-callable set of 40+** without adding UI complexity.

---

## II. What We Built

### Core Idea: The LLM Translates, the Pipeline Computes

**The value of an LLM lies not in knowing the answer, but in understanding intent.**

When a user says, "*show trade number bar chart by maturity period quarter*" the LLM can understand the request, but it should not guess the actual numbers—that is the responsibility of the data. Therefore, our design principle is:

**The LLM declares structure only; it does not perform computation.**

The LLM outputs a JSON structure that describes what operations should be performed—for example, aggregate by quarter, sum trade numbers, and render the result as a bar chart. The actual aggregation, filtering, and formatting are all executed by the frontend pipeline. The LLM produces a blueprint, not the finished result.

### Overall Architecture

- Natural-language user input
- Prompt construction (inject dataset schema + field enum values)
- LLM inference
- JSON structural declaration
- Chart shape: { "meta": { "options": { } } }

### Key Design Decisions

#### 1. The LLM does not guess numbers
This is the most important constraint in the entire design. The LLM output must not contain any computed numerical results—no sums, no averages, and no percentages. All numbers must come from pipeline execution over the raw data.

The reason is straightforward: LLMs make arithmetic mistakes, and such errors are often hard for users to detect. For financial users, however, numerical accuracy is critical; a single error can outweigh all the convenience AI provides.

#### 2. The LLM does not invent field values
When constructing the prompt, we inject the full set of enumerated values for each field. In operations such as filterBy and dateGroup, the LLM may use only values that already exist in the schema; it cannot fabricate field values such as months or statuses.

#### 3. Prompt design: two output shapes
Chart and Table are two distinct output forms. In the system prompt, we explicitly define two valid structures, and the LLM selects one based on user intent:

- Chart shape: { "_meta_": { ... }, "_options_": { ... } }
- Table shape: { "_table_meta_": { ... } }

#### 4. Transform pipeline: eight composable tools

The operations declared by the LLM are executed sequentially by the pipeline. The current toolset includes:

| Tool          | Purpose                                           |
| ------------- | ------------------------------------------------- |
| groupBy       | Group and aggregate by field                      |
| dateGroup     | Group by time granularity (year/month/week/day)   |
| filterBy      | Apply conditional filters                         |
| sortBy        | Sort results                                      |
| limit         | Keep the top N rows                               |
| aggregate     | Perform global aggregation (total, mean, etc.)    |
| inline_delta  | Compute year-over-year or month-over-month deltas |
| expandColumns | Pivot columns into rows                           |

This design fully decouples LLM intent interpretation from data processing.

#### 5. Fault tolerance and retries

LLM output does not always match the expected structure; for example, it may include extra Markdown code fences or omit required fields. We handle this in parseAiResponse through output sanitization, and we implement up to three automatic retries. On each retry, the previous error message is fed back to the LLM to guide correction.

---

## III. Three End-to-End Examples

The following three scenarios use a real dataset from the system: raw_data.xlsx (`[PLACEHOLDER: describe dataset — number of rows, key fields (product, stage, maturity_period, capture_stp_number, capture_nstp_number, is_internal, etc.), industry context — e.g., "financial transaction capture data with 37 rows across 5 products and 4 lifecycle stages"]`).

These examples illustrate two distinct kinds of friction that the LLM resolves. **Examples 1 and 2** address *user translation cost* — the manual, repetitive steps required to convert a business question into UI configuration operations. **Example 3** addresses *development latency* — the days-to-weeks gap between a new analytical need and its availability in the platform.

### Example 1: Clustered Column Chart by Comparing STP/NSTP Volumes by Product

**Business context:** Each month, the risk-control team needs to compare automated processing performance across products at the capture stage to identify which product categories require the most manual intervention.

**Without an LLM, how does the user do this?**

1. Open the chart configuration panel and select a bar chart for the first metric (e.g., capture_stp_number).
2. Find the legend field from a dropdown list of 20 fields and select product.
3. Set the aggregation method to sum.
4. Set filter is_internal = N to include only external transactions.
5. Generate the first chart.
6. Repeat steps 1–4 for the second metric (capture_nstp_number) to create a second chart.
7. Manually compare the two charts side by side.

The current UI supports only a single metric per chart, so the user must create two separate charts and visually compare them — time-consuming and prone to misinterpretation. In principle, a developer could write custom code to craft the Highcharts options for a side-by-side comparison, but that requires developer intervention for every new chart request. With the LLM, the user simply describes what they want in natural language, and the system generates the corresponding options automatically.

**With an LLM, How Does the User Do This?**

Input: "Bar chart to compare STP and NSTP numbers at the capture stage for each product, focusing only on external transactions."

JSON template generated by the LLM:

```json
{
  "_meta": {
    "categoryAxis": "product",
    "aggregationAxis": "capture_stp_number",
    "analysisFunction": "sum",
    "multipliesDimension": null,
    "chartDataFormat": "seriesGroupBy",
    "transforms": [
      { "tool": "filterBy", "params": {"field": "is_internal", "op": "eq", "value": "N"} },
      { "tool": "aggregate", "params": {"groupBy": "product", "valueField": "capture_stp_number", "func": "sum"} },
      { "tool": "filterBy", "params": {"field": "is_internal", "op": "eq", "value": "N"} },
      { "tool": "aggregate", "params": {"groupBy": "product", "valueField": "capture_nstp_number", "func": "sum"} }
    ]
  },
  "_options": {
    "chart": { "type": "column" },
    "title": { "text": "Capture Phase: STP vs NSTP Numbers by Product (External Transactions)" },
    "xAxis": { "title": { "text": "Product" } }
  }
}
```

**Pipeline Execution Flow:**

Raw data (37 rows)

- filterBy: is_internal == "N" (Keep external_transaction rows, 19 rows)
- groupBy: by=[product], sum(capture_stp_number, capture_nstp_number)
  - [ { product: "1.SWAP", capture_stp_number: 43168, capture_nstp_number: 5814 },
    { product: "3.Forward", capture_stp_number: 56021, capture_nstp_number: 1058 },
    { product: "5.Spot", capture_stp_number: 1908634, capture_nstp_number: 23451 },
    { product: "2.Flexible Forward", capture_stp_number: 328, capture_nstp_number: 227 },
    { product: "4.NDF", capture_stp_number: 446374, capture_nstp_number: 1313 } ]
- Inject into options -> render as a Highcharts column chart

**Pipeline tools used: filterBy -> groupBy**

------

> **[FIGURE 2 PLACEHOLDER: Screenshot of the rendered clustered column chart from Example 1 — comparing STP vs NSTP volume by product (SWAP, Forward, Spot, Flexible Forward, NDF) for external transactions only]**

------

### Example 2: Donut Chart for STP/NSTP Distribution

**Business context:** The risk-control team needs a quick overview of the ratio between automated processing (STP) and manual intervention (NSTP) at the capture stage. This ratio reflects the system's automation maturity — a high NSTP share signals elevated operational costs and operational risk. The team needs to confirm whether the overall distribution falls within a healthy range, and which product is the primary source of NSTP.

**Without an LLM, how does the user do this?**

No donut chart for now.

Adding a donut chart to the UI is technically possible — a developer can write the custom Highcharts options — but that means submitting a requirement, coding, testing, and releasing, a cycle of days to weeks. Since the Highcharts library is already imported, the rendering capability is already there; the real bottleneck is composing the right chart options on demand. The LLM's advantage over static code is not that it eliminates all code — it is flexibility: the LLM dynamically generates the needed `_options` block (e.g., `innerSize: "60%"` to turn a pie into a donut) without requiring a developer to add a new chart type to the UI.

**With an LLM, how does the user do this?**

**Input:** "Show a donut chart of the overall STP vs NSTP distribution across all products, with total transaction volume displayed in the center."

**JSON template generated by the LLM:**

```json
{
  "_meta": {
    "aggregationAxis": ["capture_stp_number", "capture_nstp_number"],
    "analysisFunction": "sum",
    "chartDataFormat": "donut",
    "transforms": [
      { "tool": "aggregate", "params": { "valueFields": ["capture_stp_number", "capture_nstp_number"], "func": "sum" } }
    ]
  },
  "_options": {
    "chart": { "type": "pie" },
    "plotOptions": {
      "pie": {
        "innerSize": "60%",
        "dataLabels": { "format": "{point.name}: {point.percentage:.1f}%" }
      }
    },
    "title": { "text": "Overall STP vs NSTP Distribution at Capture Stage" },
    "subtitle": { "text": "Total Transactions: XX,XXX" },
    "series": [{
      "name": "Transaction Type",
      "data": [
        { "name": "STP", "y": 0 },
        { "name": "NSTP", "y": 0 }
      ]
    }]
  }
}
```

*(Actual data filled in by the pipeline)*

**Pipeline Execution Flow:**

1. **aggregate:** Execute `sum` on both `capture_stp_number` and `capture_nstp_number` columns.
2. **inject:** Populate the STP and NSTP total values into `series.data[].y`, and the total transaction count into `subtitle.text`.
3. **render:** Highcharts renders the donut chart, automatically calculating percentages.

**Pipeline tools used: aggregate**

> **[FIGURE 3 PLACEHOLDER: Screenshot of the rendered donut chart — showing STP vs NSTP distribution with total transaction volume in center]**

------

### Example 3: Handling Divergent Queries — From Single Metric to Multi-Dimensional Drill-Down

**Business context:** Business analysis is not linear. Users typically start with a broad question, and after seeing the result, naturally generate deeper, more granular follow-up questions. Traditional hard-coded logic or UI configurations struggle to anticipate and accommodate these divergent analytical paths.

**Scenario Dialogue:**

**User Query 1:** "Show a table for NSTP number and its month-over-month (MoM) movement according to maturity period, only for SWAP and Forward products."

- **LLM-generated JSON:** Includes `filterBy` (product in [SWAP, Forward]), `groupBy` (maturity_period), `aggregate` (sum of NSTP number), `inline_delta` (compute MoM). After pipeline execution, the user sees a table: rows are maturity periods (1M, 3M, 6M), columns are NSTP count and MoM percentage change.

**User (after seeing Table 1, drills deeper):** "Good. Now show a more detailed table: break down by capture lifecycle stage as well. So show table for capture/lifecycle/settlement/confirmation NSTP number and its MoM movement according to maturity period, still for SWAP and Forward."

**The challenge for traditional hard-coded logic / UI:**

- **Query 1:** Even if the platform supports calculated fields or derived metrics, the user must first understand how to configure a MoM formula — a non-trivial step that many business users find intimidating and may skip. With a fixed-report approach, adding a new column still requires a developer to modify the report definition.
- **Query 2:** This introduces an entirely new dimension. The original table had only one dimension (maturity_period). Now a second dimension (stage) is required — essentially transforming the table from 1D to 2D (a pivot), or producing a nested grouping. Without an LLM, **this would almost certainly require developer intervention**: modifying query logic, updating the frontend table component to support multi-level headers or nested structures, testing, and releasing. The cycle would be days to weeks.

**The advantage with an LLM:**

No code changes are required. The LLM receives Query 2, understands that the user's intent is to **add a new grouping dimension on top of the existing one** while preserving all other conditions (product filter, MoM calculation). It generates the updated JSON structure:

```json
{
  "_meta": {
    "categoryAxis": ["maturity_period", "stage"],
    "aggregationAxis": "capture_nstp_number",
    "analysisFunction": "sum",
    "chartDataFormat": "pivot_table",
    "transforms": [
      { "tool": "filterBy", "params": {"field": "product", "op": "in", "value": ["SWAP", "Forward"]} },
      { "tool": "groupBy", "params": {"by": ["maturity_period", "stage"]} },
      { "tool": "aggregate", "params": {"func": "sum"} },
      { "tool": "inline_delta", "params": {"over": "month", "keep_absolute": true} }
    ]
  }
}
```

**Conclusion of Example 3:** The core value of an LLM lies not in executing a single query, but in **flexibly composing and evolving queries.** Users' analytical paths are divergent and unpredictable. The LLM acts as an adaptive adapter, dynamically mapping shifting natural-language intent into structured operation sequences that the underlying declarative pipeline can execute. This transforms the analytics platform from "passively responding to requirements" to "proactively following the user's train of thought."

> **[FIGURE 4 PLACEHOLDER: Screenshot of the pivot table from Example 3 — showing multi-dimensional breakdown by maturity period and lifecycle stage, with MoM delta columns]**

------

## IV. What Were the Results?

### Overall Comparison with the Non-LLM Approach

| Dimension                                                    | Without LLM (manual configuration)      | With LLM                                                     |
| :----------------------------------------------------------- | :-------------------------------------- | :----------------------------------------------------------- |
| User interaction steps                                       | 5-8 steps                               | 1 step (describe the request)                                |
| Development cost of extension                                | New chart types require UI form changes | No need                                                      |
| Numerical computation                                        | Deterministic (code)                    | Deterministic (pipeline); the LLM never performs arithmetic   |
| Configuration validation                                     | User errors go undetected               | Structural errors caught by validation layer + up to 3 automatic retries |
| Ability to express complex requests (e.g., month-on-month comparison) | No                                      | Yes                                                          |

### Current Limitations

- **Limited support for complex intent understanding**: descriptions involving multi-condition combinations or nested logic still sometimes require precise user phrasing.
- **Prompt robustness**: when field names contain special characters or ambiguous wording, the LLM may occasionally select the wrong field.
- **No conversational memory**: each request is processed independently, so users cannot say, "Add another filter based on the previous chart."

------

## V. Capability Boundaries: What This Can and Cannot Do

Understanding limitations is as important as understanding capabilities.

1. **World knowledge outside the dataset**: the LLM does not have access to competitor data, industry benchmarks, or the latest market developments. It may produce plausible-sounding answers, but those are generalized guesses from training data rather than business-grounded conclusions.
2. **Deterministic parsing of ambiguous intent**: a request such as "show me the sales situation" is semantically under-specified. No system can interpret it accurately without clarification. The proper solution is an intent-confirmation interaction in the UI layer, rather than expecting the LLM to guess correctly.

------

## VI. What We Learned

### "Embedded" vs. "Bolt-on"

This implementation led to a clearer understanding of AI integration patterns.

**Bolt-on AI** places an AI entry point alongside the application, where users go when they need help. Its value lies in answering questions, but it does not change the operational workflow or produce outputs that can directly drive business execution.

**Embedded AI** makes AI a step within the existing workflow. The user journey remains the same, except that one step changes from "manually filling a form" to "describing the intent in natural language." The AI output directly drives the next step, without requiring further user translation.

The key to embedded AI is that its output format must be directly consumable by the business system. This requires the design to specify up front what the AI produces, who consumes it, and how it is used, rather than integrating an LLM API first and defining the workflow later.

### Finding the Entry Point from Business Friction

How was this scenario identified? Not by asking, "What can AI do?", but by observing a concrete point of friction: **users want to explore data, but their desired presentation formats are varied**. This friction satisfied three conditions at once—natural-language input, structured output, and detectable errors—making it a suitable entry point for LLM integration.

How to systematically identify similar opportunities in existing systems is discussed in Section 7, where a reusable evaluation framework is presented.

------

## VII. Identifying AI Opportunities in Existing Systems: A Practical Framework

This document presents a specific case, but behind it lies a broader question: **in a live business system, how do we determine where an LLM is worth introducing?**

### Three Signals That Indicate a Good Fit

If a scenario meets at least two of the following three characteristics, it is worth serious evaluation.

1. **User requests are flexible and involve substantial "translation work"**

User requests cannot be fully enumerated; each one varies slightly, yet the system requires the user to translate intent into fixed operations—selecting fields, filling parameters, and clicking through forms. Rule-based systems can cover only the most common cases, while long-tail requests always wait for development cycles. The translation work itself creates no business value. A practical way to identify such cases is to look for steps where users repeatedly click without changing the underlying data, or repeatedly describe the same type of request in different words.

2. **The output is structured and errors are detectable**

If the target output is JSON, a parameter set, or a decision class, it can be validated, retried, or downgraded. By contrast, when the output is natural language for human reading, quality is much harder to verify automatically and the cost of failure is higher. The system must also be able to detect LLM errors—such as parse failures, nonexistent fields, or rendering errors—and return explicit feedback rather than silently displaying incorrect results. If errors are invisible or the cost of failure is too high, such as directly affecting fund movement, LLMs should not be introduced until the validation layer is mature enough.

3. **Business logic can be separated from LLM reasoning**

The LLM should handle intent understanding and structural declaration, while deterministic computation remains in code. This separation avoids arithmetic hallucination and gives the system a clear fallback boundary when the LLM fails. In this implementation, the LLM outputs only a JSON template, while all numerical computation is executed in the frontend pipeline.

### Two Common Cases That Are Poor Fits

Two types of scenarios are often mistakenly treated as suitable for LLMs:

| Misfit                                        | Superficially Looks Like                           | Actual Problem                                               |
| :-------------------------------------------- | :------------------------------------------------- | :----------------------------------------------------------- |
| Numerically computation-heavy tasks           | "Have AI calculate the month-on-month growth rate" | LLMs guess numbers, and the error is not controllable; such tasks should be handled by deterministic code |
| Outputs that require human aesthetic judgment | "Help me create a good-looking chart"              | "Good-looking" has no machine-verifiable standard, so the LLM cannot reliably converge on user expectations |

These requirements are not impossible, but they cannot be solved by the LLM alone. They require supporting infrastructure such as a code sandbox, memory mechanisms, or user-confirmation interactions. Introducing an LLM before those foundations exist only exposes uncertainty to users.

### A Fast Screening Question

The above can be reduced to a single question that is directly usable in design reviews:

1. **What manual, repetitive, and descriptive work is the user doing today?**
2. **If the input to that work is intent, the output is structure, and errors are detectable, then it is a viable LLM entry point.**

There is no need to wait for a dedicated AI initiative. Scan existing user workflows, identify friction points, find translation work, and focus on the places where the system acts only after the user has described what they want.

------

## VIII. Conclusion

We did not build an AI platform, nor did we replace any core modules. We inserted an LLM translation layer into a workflow step that users frequently abandoned.

This implementation led to several conclusions worth retaining:

**Small frictions are better starting points than grand plans.** The most valuable AI entry points are often not new features, but painful steps that users have been tolerating in existing workflows. Identifying those points matters more than imagining a large AI product upfront.

**Architectural constraints are a quality guarantee.** The principle that "the LLM declares structure only and does not perform computation" is not an abstract ideal; it is a practical boundary for preserving data credibility in financial scenarios. The value of the LLM lies in understanding intent, not in producing numbers.

**Embedded AI is more durable than bolt-on AI.** A standalone AI entry point is easy for users to ignore; an AI step embedded in the operational path is used and improved together with the business workflow. The way to make AI persist is to let its output directly drive the next step.

AI does not need to change everything. It only needs to remove the right step at the right place—and then evolve together with the business.

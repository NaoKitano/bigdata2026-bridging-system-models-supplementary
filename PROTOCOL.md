# Coding Protocol

**Supplementary material for:** N. Kitano, K. Hiramoto, and N. Koshizuka, "Bridging System Models and Citizen Needs: Extending Administrative Service Schemas with Dynamic Categories and Decision Rules," in *Proc. 2026 IEEE Int. Conf. Big Data (BigData)*.

**Version:** 1.0 (November 2026)
**Coder:** First author (single coder; see Section 8)

This protocol describes how the data in this repository were produced: how services were selected, how eligibility conditions were decomposed into condition units, how each unit was coded, how services were tagged with standard categories, and how draft dynamic categories were derived. It contains definitions, decision rules, and boundary examples so that third parties can check or reproduce each coding decision.

---

## 1. Purpose and scope

The coding evaluates the **representational coverage** of the citizen-centric data model (Section V of the paper): whether information on administrative service systems and published eligibility conditions can be expressed with the standard vocabulary of the Municipal Standard Open Data Set "Administrative Service Information" (Definition Document B, as of Aug. 1, 2026).

The coding does **not** evaluate matching accuracy, eligibility determination, the acquisition of citizens' states and needs, or the conversion of natural-language conditions into machine-readable rules.

Terminology follows the paper. An *administrative service system* is the legal and institutional scheme under which services are provided. A *service* is what a citizen uses.

## 2. Data source

| Item | Value |
|---|---|
| Municipality | Sapporo City, Japan |
| Domain | Administrative services for single-parent families |
| Sources | Public web pages of Sapporo City, including the Sapporo City Child-Rearing Information Site |
| Access date | October 10, 2026 |
| Number of services | 16 (7 nationwide, 9 nearly nationwide) |
| Language of sources | Japanese |

### 2.1 Selection of services

The candidate list was compiled by matching the single-parent items of the Universal Menu [23] against the single-parent support pages of Sapporo City. A service was included if it met all of the following:

1. It is an administrative service for individuals (cash benefit, loan, subsidy, discount, support service, counseling, or facility).
2. It is listed on Sapporo City's single-parent support pages.
3. Its page states conditions on who can use it.

Items were excluded if they were information provision only (e.g., guidance on child-rearing after divorce, a LINE information service), introductions of organizations, benefits that had already ended, surveys or plans, or items not listed on Sapporo City's single-parent support pages.

### 2.2 Service IDs

Service IDs (S01–S19) follow the item numbers of the candidate list. IDs S09–S11 are missing because those items were excluded:

- S09: water and sewerage fee reductions were not found on Sapporo City's pages.
- S10 and S11: the child supplement to pensions and nursery-fee reductions appear only on pages that are not single-parent support pages.

The list of services and their URLs is in `services.csv`.

### 2.3 Commonality

| Label | Definition |
|---|---|
| Nationwide | The administrative service system is defined by national law or a national scheme and is provided in all municipalities (S17 is a JR scheme provided nationwide) |
| Nearly nationwide | The service is based on a national subsidy program or a common model and is provided by many municipalities, possibly under different names or conditions |

S19 (parent–child contact support) was classified as nearly nationwide; this classification involved judgment.

---

## 3. Step 1: Decomposition into condition units

### 3.1 Sections read

For each service page, statements in the following sections were read. Japanese section names are given in parentheses; the `section` column of `condition_units.csv` uses the English labels.

| Section | Japanese | Content |
|---|---|---|
| Target person | 対象者 | Who can use the service |
| Reason | 事由 | Reasons that make a person eligible (e.g., death of a parent) |
| Disqualification | 欠格 | Conditions under which a person cannot use the service |
| Loss of eligibility | 喪失 | Events after which eligibility ends |
| Income limit | 所得制限 | Income thresholds |
| Adjustment | 調整 | Adjustment with other benefits |
| Payment category | 支給区分 | Categories that determine the level of support |
| Cost-sharing | 負担 | Categories that determine the user's cost share |
| Procedure | 手続 | Procedures such as guarantors or certificates |
| Exemption | 免除 | Effects such as exemption from repayment |

### 3.2 Decision rules

**R1-1 (single requirement).** A condition unit contains exactly one requirement. Statements were split at conjunctions and enumerations whenever the parts can be satisfied independently.

**R1-2 (alternatives on the same requirement).** Alternatives that ask about the same requirement are kept in one unit.
*Example:* "a mother who has custody of a child, or a father who has custody of and shares a livelihood with a child, or a person who raises the child in place of the parents" is one unit (U2), because all alternatives ask about the caregiving relationship.

**R1-3 (negative conditions).** Disqualification and loss-of-eligibility statements are kept as units. They are recorded as stated (e.g., "the child is placed in foster care"), and the section label records that they are negative.

**R1-4 (excluded content).** Benefit amounts, payment dates, required documents, and contact information were not extracted. The exception is a document requirement that itself implies a condition.

**R1-5 (non-eligibility units).** A unit that does not define who can use the service is kept but coded as class E (Section 4.4) and excluded from all eligibility analyses:
- procedures, e.g., whether a joint guarantor is required (U40) or submission of a certificate (U79);
- effects, e.g., exemption from repayment upon continued employment (U56, U62).

**R1-6 (support-level conditions).** Conditions that differentiate the level of support or the cost share by the user's state are treated as eligibility conditions, because they define which users receive which treatment.
*Examples:* whether the household is exempt from municipal tax (U54, U82).

### 3.3 Result

The decomposition yielded 94 condition units (U0–U93): 90 eligibility conditions and 4 class-E units. Each unit records the service ID, the section, the original Japanese text (summarized where the page was long), and an English summary.

---

## 4. Step 2: Coding of condition units

Each condition unit is coded on four dimensions. Codes are recorded in `condition_units.csv`.

### 4.1 Reference target

What the condition refers to. The first four values correspond to classes in Fig. 2 of the paper. The next three capture what Fig. 2 cannot represent.

| Value | Japanese | Definition |
|---|---|---|
| Attribute | 属性 | A relatively static attribute of a person (address, academic background) |
| Event | 出来事 | A fact that occurs at a point in time (death, divorce, marriage, moving out, a protection order) |
| State | 状態 | A situation that holds over a period (being a single parent, a child's age, income, enrollment, housing) |
| Need | 要望 | What the person seeks from the government |
| Relationship | 関係 | A relationship between persons (custody, support, shared livelihood, living apart) |
| Use of administrative service systems | 制度利用 | Receiving or using another administrative service system, including its history and adjustments |
| Administrative judgment | 行政判断 | A discretionary determination by the government ("recognized as necessary") |
| Procedure | 手続 | Class-E units only |

Decision rules:

- **R2-1 (income).** Income and tax status are states of the person whose income is assessed (U17, U23, U54).
- **R2-2 (age criteria).** Age criteria on a child are states of the child (U0, U25). The exception is a unit that asks whether the applicant supports the child: that is a relationship, and the age criterion is recorded under temporality (U41, U47).
- **R2-3 (other services).** Receiving or having received another service, and adjustments with other benefits, are use of administrative service systems (U20, U43, U45). This applies even when the other system is a social insurance scheme (U21 public health insurance).
- **R2-4 (future events).** Future events that end eligibility (marriage, moving out) are events, with temporality "future cause of loss" (U31, U33).
- **R2-5 (residence).** Residence in a municipality or in Japan is an attribute (U12, U22).
- **R2-6 (government recognition).** Conditions that require the government to recognize necessity or suitability are administrative judgments, even when they describe the person's circumstances (U44, U66, U81).
- **R2-7 (alternatives).** When a unit lists alternatives, the reference target is that of the element the unit is mainly about, i.e., the element not already covered by other units of the same service.
  *Example:* U49 "a recipient of the Child Rearing Allowance or at an equivalent income level" is coded as use of administrative service systems.

### 4.2 Related party

Whose condition it is.

| Value | Definition |
|---|---|
| Applicant | The person who applies |
| Child | The child concerned |
| Other parent | The child's other parent (former spouse, deceased parent, parent living apart) |
| Household members | The household as a whole, or co-resident relatives |
| Two or more parties | The condition concerns the relationship between two or more of the above |

For "two or more parties", the parties are recorded with a hyphen: Applicant–Child, Child–Other parent, Child–Other parent/new spouse, Applicant–Other parent, Applicant–Other parent/Child.

- **R3-1 (other persons).** A condition "involves persons other than the applicant" if its related party is anything other than Applicant.
- **R3-2 (single-parent household).** "Single-parent household" is coded as Household members, because it describes the composition of the household (U34, U63).

### 4.3 Temporality

The temporal character of the condition.

| Value | Japanese | Definition | Example |
|---|---|---|---|
| Current | 現在 | Holds at the time of application, no temporal element | U5 the other parent has a severe disability |
| Occurred fact | 発生事実 | An event has occurred | U4 a parent has died |
| Age criterion | 年齢基準 | An age limit or age range | U0 until the March 31 after the child turns 18 |
| Continuation period | 継続期間 | A state has continued for a period | U7 abandoned for one year or more |
| Elapsed period | 経過期間 | Time elapsed since an event | U38 less than 7 years since becoming a single-parent family |
| Previous-year criterion | 前年基準 | Assessed on the previous year's income or tax | U17 income limit |
| Past history | 過去履歴 | Has or has not done or received something in the past | U45 has not previously received the benefit |
| Temporary present | 現在（一時的） | A temporary circumstance at present | U70 temporarily needs help with daily living |
| Future plan | 将来（予定） | A planned future event | U76 men before divorce may consult |
| Future cause of loss | 将来（喪失事由） | A future event that ends eligibility | U29 starts receiving public assistance |

All values except Current are counted as temporal (`temporal = yes`).

- **R4-1 (most specific value).** When more than one temporal element is present, the most specific value is recorded.
- **R4-2 (time vs. age).** Continuation period, elapsed period, and past history concern the passage of time. An age criterion concerns a person's age.

### 4.4 Expressibility (classes A–E)

Whether the condition can be expressed with the category codes of the standard vocabulary.

| Class | Definition |
|---|---|
| A Direct expression | Can be expressed directly with a category code |
| B Value/subdivision added | Can be expressed by attaching a value (threshold, age, grade) or a subdivision to one category code |
| C Combination/relationship/time | Can be expressed by combining codes, or by adding a relationship or a temporal relation (future, elapsed period) to codes |
| D No vocabulary | At least one essential element has no corresponding category code |
| E Not an eligibility condition | Procedures, evidence, or effects (Section 3.2, R1-5) |

Classes A, B, and C are regarded as expressible. Codes used are recorded in the `category_codes` column. For class D, the nearest code is recorded in parentheses as "near".

#### Procedure

1. **Identify the focal element(s) of the unit.**
   - Set aside residence in the municipality when it accompanies another element (R5-3).
   - Set aside a restatement of the service's general target (single-parent household, CBF_03) when another element is present.
   - If nothing remains after setting these aside, the restated element is the focal element.
2. **Find a code for each focal element** in the seven code tables for individuals (LS, CBF, CPS, CN, CDS, CDN, JDN) or in the Area table (AC).
3. **Assign the class:**
   - one focal element with a direct code → A;
   - one code plus a value or subdivision → B;
   - two or more codes, or a code plus a relationship or a temporal relation → C;
   - any essential focal element without a code → D.

#### Decision rules

- **R5-1 (near codes).** A code counts only if it denotes the same concept as the condition. If the closest code denotes a broader or different concept, the unit is D and the code is recorded as "near" (e.g., custody → near CBF_02).
- **R5-2 (income thresholds).** An income condition on the applicant or the household is B: "low income" (CDS_18) plus a threshold value (U17, U23). An income condition that depends on another person's income or on adding child support payments is D, because no code expresses that relationship (U18, U19, U24).
- **R5-3 (residence).** A residence condition is expressed with the Area (AC) code table, which is not among the seven tables for individuals. It is therefore C, a combination of the person's address and an area code (U12, U22, U42). When residence accompanies another element, it is set aside (step 1); e.g., U69 "a single-parent household residing in the city" is A (CBF_03).
- **R5-4 (subdivisions).** An event or state that is a subdivision of a code is B, e.g., divorce as a subdivision of LS_04 "marriage/divorce" (U3), or a DV protection order as a subdivision of CBF_11 "crime victim" (U8).
- **R5-5 (alternatives).** When a unit lists alternatives, the class is that of the most expressible alternative that covers the unit's main element (R2-7), and the codes of that alternative are recorded.
  *Examples:* U49 is B via the income alternative (CDS_18 + threshold). U70 is A because its main listed temporary circumstances (childbirth, job hunting, illness, disaster, etc.) are directly expressed by LS, CDS, or JDN codes.
- **R5-6 (planned and future events).** A planned or future event is C: the event code plus a temporal relation (U31, U76, U85).
- **R5-7 (other services).** No standard code expresses receiving or having received another administrative service system. Such units are D unless an alternative is expressible (R5-5).
- **R5-8 (administrative judgment).** Administrative judgments are always D.

---

## 5. Step 3: Service-side tagging and SKOS mapping (RQ1)

Each of the 16 services is tagged in `service_tags.csv`.

| Column | Rule |
|---|---|
| Purpose | The purpose of the service written as a user need ("I want …"), based on the service's description |
| State-side tags | CBF and CDS codes for states of the person the service is intended for |
| Event tags | LS codes for events that make the person eligible, if the page states them |
| Need tags (CN) | CN codes for the concern the service addresses; more than one may be assigned |
| Need tags (CDN) | CDN codes that are closest to the purpose; "—" if none |
| CDN correspondence | SKOS mapping relation between the purpose and the CDN code(s) (Section 5.1) |
| Form (CPS) | CPS code for the form of support (recorded but not used in Table II) |
| Constraints | States or values that the standard vocabulary cannot express for this service |

- **R6-1 (tagging rule).** A tag is assigned if the page states or directly implies the category. Tags are not assigned from general knowledge of the administrative service system.
- **R6-2 (CN codes).** CN codes are assigned for the concerns that the service's purpose addresses, as described on its page. More than one CN code may be assigned when the purpose covers more than one concern (e.g., S04: CN_02 "work" and CN_05 "money").

### 5.1 SKOS mapping criteria (purpose ↔ CDN)

CDN codes are defined for disaster victims. The disaster context itself is not counted as a difference; the comparison concerns the object and form of support.

| Relation | Criterion | Example |
|---|---|---|
| exactMatch | The CDN concept denotes the same object and the same form of support as the purpose | S03 "I want to borrow funds" ↔ CDN_24 |
| closeMatch | Same object of support, but the form or scope differs | S01 living-expense benefits ↔ CDN_23 disaster support funds / condolence payments |
| relatedMatch | The CDN concept concerns an associated but different object | S02 medical expense burden ↔ CDN_15 |
| none | No CDN concept concerns the object of support | S17 commuting costs |

- **R6-3 (multiple CDN codes).** When more than one CDN code is assigned, the relation for the service as a whole is recorded. It is closeMatch if the codes together cover the purpose but no single code does (S15).

---

## 6. Step 4: Draft dynamic categories (RQ3)

Draft dynamic categories were derived from the same data:

1. For each service, describe the state and the need it responds to as a "state × need" pair (`service_state_need.csv`).
2. Where the standard tags could not distinguish services (Section V-B of the paper), subdivide states and needs using the service descriptions and the condition units.
3. Give each draft category an ID (RS01–RS11 for states, RN01–RN14 for needs), its closest match in the standard vocabulary, and the condition units that motivate it (`dynamic_categories.csv`).
4. Position each draft category as a skos:narrower concept of a standard category where possible, so that data tagged with the current vocabulary remain valid.

The draft categories are derived from the evaluation data itself. They are proposals that illustrate the requirements in Section VI-B of the paper. They are not validated categories.

---

## 7. Aggregation

- All percentages use the 90 eligibility conditions as the denominator; class-E units are excluded.
- Expressibility rate = (A + B + C) / number of conditions in the group.
- Percentages are rounded to the nearest whole number.
- Aggregated tables are in `summary.csv` and correspond to Table I, Table III, and the figures reported in Section V-C of the paper.

## 8. Coder and limitations

- All decompositions and codings were made by the first author alone, following this protocol. Inter-coder reliability was not assessed.
- This protocol, the condition units with their original Japanese text, and all codings are published so that third parties can verify each decision.
- Web pages may change after the access date. The summarized Japanese text in `condition_units.csv` records what was read.
- Code labels follow the Municipal Standard Open Data Set (Definition Document B, as of Aug. 1, 2026). The official code tables are published by the Digital Agency [12].

## 9. Files

| File | Content | Paper |
|---|---|---|
| `README.md` | Overview of the repository and key figures | — |
| `PROTOCOL.md` | This document | Section V-A |
| `services.csv` | 16 services: ID, Japanese and English names, commonality, URL | Section V-A |
| `condition_units.csv` | 94 condition units with codes on four dimensions | Table I, Table III, Section V-C |
| `service_tags.csv` | Service-side tags and SKOS mapping | Table II |
| `summary.csv` | Aggregated counts and rates | Table I, Table III, Section V-C |
| `service_state_need.csv` | State × need description of each service | Section V-D |
| `dynamic_categories.csv` | Draft state (RS) and need (RN) categories | Tables IV and V |

### 9.1 Columns of `condition_units.csv`

| Column | Description |
|---|---|
| `unit_id` | U0–U93 |
| `service_id` | S01–S19 |
| `section` | Section label (Section 3.1) |
| `text_ja` | Condition unit in Japanese (summarized from the page) |
| `text_en` | English summary |
| `reference_target` | Section 4.1 |
| `related_party` | Section 4.2 |
| `related_party_group` | Applicant / Child / Other parent / Household members / Two or more parties |
| `temporality` | Section 4.3 |
| `temporal` | yes / no |
| `class` | A–E (Section 4.4) |
| `class_label` | Name of the class |
| `category_codes` | Codes used for the expression, or the nearest code for D |

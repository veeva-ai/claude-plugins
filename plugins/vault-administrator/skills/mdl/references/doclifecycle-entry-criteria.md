# Document Lifecycle Entry Criteria: the `entry_criteria` XML

Read this before writing or changing the checks a document must pass to enter a document lifecycle
state. On a document lifecycle the criteria are not components. All criteria for a state are one
XML value in the `entry_criteria` attribute of `Doclifecyclestate`. Do not use
`Objectlifecyclestateentrycriterion` or any object lifecycle shape here;
`lifecycle-rule-xml-conventions.md` compares the two families.

Because the attribute replaces the whole value, retrieve the state's existing criteria first
(SKILL.md Step 2) and resend them with the change. Say that to the user before a push.

## Statement shape

```text
ALTER Doclifecycle <lifecycle_name> (
   MODIFY Doclifecyclestate <state_name> (
      entry_criteria({ <rules>...</rules> })
   )
);
```

- The new XML replaces every criterion on the state. `entry_criteria()` with nothing in it removes
  them all.
- The Planned state (`planned__v`) cannot carry `entry_criteria` (`GEN-FMODS-II-1088`).
- The text between the braces is 128,000 characters at most.
- A literal `}` inside the XML is written `\}`. In XML text write `&lt;`, `&gt;` and `&amp;`.
- There is no `order`, `label` or `active` on a rule. Rules and actions apply in the order written.

A new state takes its criteria in the same statement, and needs `active` as well as `label` and
`order` (`GEN-FADDS-PR-1006` without it):

```text
ALTER Doclifecycle <lifecycle_name> (
   ADD Doclifecyclestate <state_name> (
      label('<label>'),
      active(true),
      order(<order>),
      entry_criteria({ <rules>...</rules> })
   )
);
```

### In a workspace

The XML is a flat file beside the lifecycle's `.mdl`:

```text
components/Doclifecycle/<lifecycle_name>/
  <lifecycle_name>.mdl
  Doclifecyclestate.<state_name>.entry_criteria.xml
```

and the state's block in the `.mdl` points at it:

```text
      entry_criteria(@Doclifecyclestate.<state_name>.entry_criteria.xml),
```

A push deploys the lifecycle with `RECREATE`, which resets any attribute the state block does not
state. A real state block holds `label`, `active`, `description`, `order`, `cancel_state`,
`skip_cancel_state`, `skip_entry_actions_cancel_state`, `entry_criteria`, `entry_action`,
`user_action` and `security_settings`. Copy the state's existing block from the pulled `.mdl` and
edit only the `entry_criteria(...)` line and its sidecar file. Do not write a state block from
memory: a `description` left out is reset to empty. One invalid rule fails the whole push and
nothing deploys. A folder per state with its own `.mdl` is not read.

## The XML document

```xml
<rules>
  <rule>
    <expression ... />
    <actions>
      <action type="...">
        ...
        <errorMessage>...</errorMessage>
      </action>
    </actions>
  </rule>
</rules>
```

- The root is `<rules>`, holding one or more `<rule>`.
- Each `<rule>` holds one `<actions>` with at least one `<action>`, and at most one `<expression>`
  before it. The `<expression>` is the rule's condition: the criteria in the rule are enforced only
  for documents that meet it. A rule without one always applies.
- Each `<action>` is one criterion. Write one `<action>` per check.
- `<errorMessage>` is optional, a child of `<action>` (not of `<rule>` or `<EntryCriterion>`), one
  per action, 500 characters at most.

## Criterion types

Take the `type` from this table, chosen by what the requirement checks. Do not compose one from the
English of the ask. Every value is case-sensitive.

| Requirement | `<action type="...">` | Inside |
|---|---|---|
| A field on the document | `CHECK_ENTRY_CRITERIA` | `<EntryCriterion type="PropertyMeetsRuleCondition">` with one `<expression>` |
| The document has content | `CHECK_ENTRY_CRITERIA` | `<EntryCriterion type="ContentHasBeenUploaded" />` |
| A relationship of a type exists | `CHECK_ENTRY_CRITERIA` | `<EntryCriterion type="RelationshipExists" property="<relationship_type>" />` |
| A rendition of a type exists | `CHECK_ENTRY_CRITERIA` | `<EntryCriterion type="RenditionExists" compareValue="<rendition_type>" />` |
| Version binding | `CHECK_ENTRY_CRITERIA` | `<EntryCriterion type="VersionBinding" property="AllDocumentsBoundToSteadyState" />` or `property="AllDocumentsExplicitlyBound"` |
| A formula that must be true | `documentLifecycleEntryCriteria.all.validateFormulaEvaluatesToTrue` | formula text in `<expression>` |
| Content is not checked out | `platform.all.validateCheckedOutDocumentLife` | a `<publicKey>` element |
| A Document Readiness count | `documentLifecycleEntryCriteria.all.docReadinessFieldEntryCriteria` | `<field_key>`, `<operator_key>`, `<condition_value>` |

`CHECK_ENTRY_CRITERIA` is a wrapper: each `<action>` holds exactly one `<EntryCriterion>`. The
other three types are flat and take no wrapper. The types `PropertyHasNonNullValue` and
`PropertyHasSpecificValue` are deprecated and fail with `GEN-EALT-UE-801`; use
`PropertyMeetsRuleCondition`.

### Field

```xml
<action type="CHECK_ENTRY_CRITERIA">
  <EntryCriterion type="PropertyMeetsRuleCondition">
    <expression operator="isNotBlank">
      <expression operator="field" type="string"><value>Document.summary__c</value></expression>
    </expression>
  </EntryCriterion>
</action>
```

The field is `Document.<field_name>`, lowercase, never `Object.<object>.<field>`. `type` goes only
on the `field` and `value` leaves, never on the operator node. The operator rules are under "Field
condition operators" below.

### Content, relationship, rendition, version binding

```xml
<action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="ContentHasBeenUploaded" /></action>
<action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="RelationshipExists" property="references__v" /></action>
<action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="RenditionExists" compareValue="viewable_rendition__v" /></action>
<action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="VersionBinding" property="AllDocumentsBoundToSteadyState" /></action>
```

`ContentHasBeenUploaded` takes no other attributes or children. `property` on `RelationshipExists`
is the document relationship type's key, `compareValue` on `RenditionExists` is the rendition
type's key, and both must exist for the lifecycle.

### Formula is true

```xml
<action type="documentLifecycleEntryCriteria.all.validateFormulaEvaluatesToTrue">
  <expression>AND(NOT(ISBLANK(Document.summary__c)), Document.page_count__c &gt; 1)</expression>
  <errorMessage>Summary is required.</errorMessage>
</action>
```

- `<expression>` holds formula text, not nested elements, and the formula returns a Yes/No value.
- Write every document field with the `Document.` prefix, inside the formula too. A bare field name
  fails with `GEN-FMODS-II-1035`.
- Constructs that work: `NOT`, `ISBLANK`, `AND`, `Today()`, `||`, `=`, `>`, `TEXT()`,
  `Document.created_by__v`, `Document.last_modified_by__v`.
- Compare a picklist with `=` and the value name: `Document.risk_assessment__c = "high__c"`, or
  `TEXT(Document.risk_assessment__c) = "high__c"`.
- Only fields of the document. No `User`, no `owner__v`, no relationship paths (`__vr`, `__cr`).
- Write no key on a formula action.

### Content is not checked out

```xml
<action type="platform.all.validateCheckedOutDocumentLife">
  <publicKey>content_not_checked_out__c</publicKey>
</action>
```

`<publicKey>` is required, as an element, lowercase and ending in `__c`. Without it the action
fails with `OLC-FMODS-II-12598`.

### Document Readiness

```xml
<action type="documentLifecycleEntryCriteria.all.docReadinessFieldEntryCriteria">
  <field_key>outstanding_document_checks__sys</field_key>
  <operator_key>eq</operator_key>
  <condition_value>0</condition_value>
</action>
```

| Element | Rule |
|---|---|
| `<field_key>` | `outstanding_document_checks__sys` or `outstanding_document_warnings__sys`. No other value |
| `<operator_key>` | `eq`, `ne`, `gt`, `lt`, `gte`, `lte`, `isBlank` or `isNotBlank`, written exactly |
| `<condition_value>` | a whole number, required for every operator, `isBlank` and `isNotBlank` included |

Document Readiness has to be available in the Vault. Say so when writing this criterion.

## Field condition operators

This is the check inside a `PropertyMeetsRuleCondition` criterion.

| Field type | `type` | Operators |
|---|---|---|
| Text | `string` | `eq`, `ne`, `startsWith`, `in`, `notIn`, `isBlank`, `isNotBlank` |
| Picklist | `string` | `eq`, `ne`, `in`, `notIn`, `isBlank`, `isNotBlank` |
| Reference (document type, subtype, classification) | `string` | `eq`, `ne`, `in`, `notIn`, `isBlank`, `isNotBlank` |
| Number | `number` | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `isBlank`, `isNotBlank` |
| Yes/No (Boolean) | `boolean` | `eq`, `ne`, `isBlank`, `isNotBlank` |
| Date | `date` | `eq`, `ne`, `lastDays`, `nextDays`, `in`, `notIn`, `isBlank`, `isNotBlank` |
| DateTime | `datetime` | `eq`, `ne`, `isBlank`, `isNotBlank` |

Vault does not enforce this menu for document entry criteria: an operator on the wrong field type
deploys. Follow the menu anyway. It differs from the object lifecycle menu, which has no `notIn`,
`gte` or `lte` and no `ne` on a Yes/No field.

| Operator | Children |
|---|---|
| `eq`, `ne` | one `field`, one `value` of the same `type` |
| `gt`, `gte`, `lt`, `lte` | one `field`, one `value`. Number fields only |
| `startsWith` | one `field`, one `value`. Text fields only, not picklist or reference fields |
| `in`, `notIn` | one `field`, then one `value` per listed value. Never join values with commas |
| `isBlank`, `isNotBlank` | one `field`, no `value` |
| `lastDays`, `nextDays` | one `date` field, one `value` with `type="number"`, the number of days |

- `type` is required on every `field` and `value`, lowercase. The `field` comes first.
- A picklist value is its value name (`high__c`), not its label. A number is digits, a Yes/No value
  is `true` or `false`, a date is `2026-12-31`, a DateTime is `2026-01-01T00:00:00Z`.
- The field must exist for the lifecycle's document types. `type__v`, `subtype__v` and
  `classification__v` are allowed. Look a field up by its API name, not its label, in the document
  properties metadata.
- `Document.status__v` in a Field condition fails with `GEN-EALT-UE-801` and no reason.
- One operator node is one check. Do not write an `and` or `or` node inside a criterion. Vault
  accepts an `and` there, but do not rely on it: write one `<action>` per check, or a Formula
  criterion for compound logic.

## The rule condition

The optional `<expression>` directly under `<rule>` decides whether the rule applies at all. It is
not the Field check and not the Formula criterion. Do not confuse them.

```xml
<rules>
  <rule>
    <expression operator="eq">
      <expression operator="field" type="string"><value>Document.region__c</value></expression>
      <expression operator="value" type="string"><value>us__c</value></expression>
    </expression>
    <actions>
      <action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="RenditionExists" compareValue="viewable_rendition__v" /></action>
    </actions>
  </rule>
</rules>
```

- Operators: `eq`, `ne`, `gt`, `gte`, `lt`, `lte` (number fields only), `startsWith` (text),
  `in`, `notIn`, `isBlank`, `isNotBlank`, and `and`.
- `and` is allowed here: two or more comparison nodes, never another `and` and never a bare `field`
  or `value`.
- With `formulaConditionType="true"` on `<rule>`, `<expression>` holds formula text, for example
  `<expression>Document.size__v &gt; 0</expression>`. Fields keep the `Document.` prefix and the
  formula returns a Yes/No value.
- Formula-type document fields are not supported in conditions, except annotation-related ones.

## Keys

| Action | Key |
|---|---|
| `CHECK_ENTRY_CRITERIA` | `actionPublicKey` attribute, optional. Lowercase, ending in `__c`, unique across all rules of the state |
| Formula | none. Write no key |
| Checked out | `<publicKey>` element, required |
| Document Readiness | `actionPublicKey` attribute, optional, same format |

Vault generates a key where none was written, so a retrieved value has them.

## Complete example

A field check, a content check and a Document Readiness check on one state, one `<action>` each:

```text
ALTER Doclifecycle my_document_lifecycle__c (
   MODIFY Doclifecyclestate in_review__c (
      entry_criteria({ <rules><rule><actions><action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="PropertyMeetsRuleCondition"><expression operator="isNotBlank"><expression operator="field" type="string"><value>Document.summary__c</value></expression></expression></EntryCriterion></action><action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="ContentHasBeenUploaded" /></action><action type="documentLifecycleEntryCriteria.all.docReadinessFieldEntryCriteria"><field_key>outstanding_document_checks__sys</field_key><operator_key>eq</operator_key><condition_value>0</condition_value></action></actions></rule></rules> })
   )
);
```

The state's existing rules go in the same value, ahead of or after these.

## Errors that name the cause

| Vault returns | Cause |
|---|---|
| `GEN-FMODS-II-1088` | `entry_criteria` on `planned__v` |
| `OLC-FMODS-II-12511` | a rule without `<actions>`, or an empty one |
| `OLC-FMODS-II-12598` | wrong case in an action `type`; `condition_value` missing; a checked-out action without `<publicKey>` |
| `GEN-FMODS-II-1023` | wrong case or an unknown value for an `<EntryCriterion type>`, a `VersionBinding` value or an operator; `startsWith` on a picklist; a relationship type, rendition type or field that does not exist |
| `DLC-FMODS-II-12509` | a field that does not exist, in a rule condition |
| `OLC-FMODS-II-1044` | `type` in capitals or missing on a `field` or `value` |
| `GEN-FMODS-402` | `type` written on the operator node; `&`, `<` or `>` not escaped |
| `GEN-FMODS-II-1035` | a formula with a field that lacks the `Document.` prefix, `owner__v`, a relationship path or `User`, or one that does not return Yes/No |
| `GEN-FMODS-II-1245` | a rule-level formula condition that does not return Yes/No |
| `OLC-FMODS-II-12507` | `and` with one operand |
| `OLC-FALT-II-12789` | an `<errorMessage>` over 500 characters |
| `OLC-FALT-II-12771`, `GEN-FALT-II-1063` | an `actionPublicKey` in the wrong format, or a duplicate |
| `GEN-FADDS-PR-1006` | a new state without `active` |
| `GEN-EALT-UE-801`, status `EXCEPTION`, no reason | a deprecated criterion type; `or` in a criterion; `RelationshipExists` without `property`; a Field criterion without `<expression>`; `Document.status__v` in a Field condition |

When a statement fails with `GEN-EALT-UE-801` and no message, check those causes first.

## After it runs

Retrieve the lifecycle again and read the state's `entry_criteria`. Vault adds generated keys and
re-cases formula function names (`NOT(ISBLANK(...))` comes back as `Not(IsBlank(...))`), which is
not a failure. Then have the user try the state change on a test document: the XML being accepted
does not prove the check does what was asked.

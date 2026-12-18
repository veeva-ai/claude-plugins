# Document Lifecycle Entry Actions: the `entry_action` XML

Read this before writing or changing what Vault does by itself when a document enters a document
lifecycle state: set a field, send a notification, set a new major version, start a workflow, move
a referencing record. On a document lifecycle the entry actions are not components. All of them
for a state are one XML value in the `entry_action` attribute of `Doclifecyclestate`. Do not use
`Objectlifecyclestateentryaction` or any object lifecycle shape here;
`lifecycle-rule-xml-conventions.md` compares the two families.

Because the attribute replaces the full list of rules, retrieve the state's existing rules first
(SKILL.md Step 2) and resend them with the change. Say that to the user before a push.

## Statement shape

```text
ALTER Doclifecycle <lifecycle_name> (
   MODIFY Doclifecyclestate <state_name> (
      entry_action({<?xml version="1.0" encoding="UTF-8"?>
<rules><rule><actions><action type="CHECK_ENTRY_ACTION"><EntryAction type="SetNewMajorVersion" /></action></actions></rule></rules>
})
   )
);
```

- The value replaces the full list of rules. To add one rule, send every existing rule and the new
  one. `entry_action()` with nothing in it removes them all. A `MODIFY` that does not mention
  `entry_action` leaves the rules alone.
- The Planned state (`planned__v`) cannot have entry actions (`GEN-FMODS-II-1088`).
- The whole value, XML declaration included, is 128,000 characters at most. The declaration is
  optional.
- A literal `}` inside the XML is written `\}`.
- A rule has no `order`, `label` or `active`. Rules and actions run in the order written. `label`,
  `active` and `order` belong to the state, and matter only on `ADD Doclifecyclestate`, where
  `active` is required.
- `skip_entry_actions_cancel_state` on the state cannot be `true` while `skip_cancel_state` is
  `true` (`DLC-FADDS-II-19024`).

### In a workspace

The rules are a flat file beside the lifecycle's `.mdl`, named
`Doclifecyclestate.<state_name>.entry_action.xml`, and the state's block points at it:

```text
   Doclifecyclestate approved__c(
      ...
      entry_action(@Doclifecyclestate.approved__c.entry_action.xml)
   ),
```

A push deploys the lifecycle with `RECREATE`, which resets any attribute the state block does not
state. A real state block also holds `label`, `active`, `order`, `description`, `cancel_state`,
`skip_cancel_state`, `skip_entry_actions_cancel_state`, `entry_criteria`, `user_action` and
`security_settings`. Copy the state's existing block from the pulled `.mdl` and edit only the
`entry_action(...)` line and its sidecar file. Do not write a state block from memory: a
`description` left out is reset to empty. There is no folder or `.mdl` per state, and a folder
`Doclifecyclestate/<state_name>/` is not read: `vault config push --dry-run` reports no change and
no error.

## The XML document

```xml
<rules>
  <rule>
    <expression ... />
    <actions>
      <action type="...">
        ...
      </action>
    </actions>
  </rule>
</rules>
```

- The root is `<rules>`, holding one or more `<rule>`.
- Each `<rule>` holds one `<actions>` with at least one `<action>`, and at most one `<expression>`
  before it, the condition for running the rule's actions. A rule without one always runs.

## Action types

Take the `type` from these tables, chosen by what the requirement does. Do not compose one from the
English of the ask. Every value is case-sensitive.

| Requirement | `<action type="...">` | Shape |
|---|---|---|
| A built-in entry action (next table) | `CHECK_ENTRY_ACTION` | wrapper, with exactly one `<EntryAction type="..." />` child |
| Start a workflow | `documentLifecycleEntryAction.all.runWorkflow` | flat, attribute `objectWorkflow` |
| Change the state of a record that references the document | `documentLifecycleEntryAction.all.updateReferencingObjectState` | flat, child elements |
| Generate a signature page | `documentLifecycleEntryAction.all.generateSignaturePage` | flat, nothing inside (Vault adds its keys) |
| Delete annotation comments on latest version only | `documentLifecycleEventAction.all.deleteAnnotationsAction` | flat, nothing inside |
| Check out to, check in from, or cancel editing in Microsoft Office | `documentLifecycleEntryAction.all.checkOutEntryActionTypeName`, `...checkInEntryActionTypeName`, `...cancelEditEntryActionTypeName` | flat, children `<actionLabel>` and `<notificationCondition>` |

The latest-version-only delete type says `EventAction`, not `EntryAction`.

Not covered here yet: app-specific entry actions (`documentLifecycleEntryAction.quality_v.*`,
`Documentaction.com.veeva...`) and Create Related Document or Binder. SKILL.md says what to do
with an action that is not covered.

Built-in actions, the `type` of the `<EntryAction>` child:

| Requirement | `<EntryAction type="...">` | Attributes |
|---|---|---|
| Set a field using a formula | `SetFieldFromFormula` | `property`, `expression`, `treatBlankAsZero`, `errorHandlingType` |
| Set a date field to today if it has no value | `SetPropertyToCurrentDateIfNull` | `property` |
| Clear a field that has a value (Admin UI: Set to blank if field has a value) | `SetPropertyToNull` | `property` |
| Send a notification | `SendANotification` | `notificationTemplateName`, `notificationUserIds`, `notificationGroupIds`, `notificationRoleIds` |
| Set a new major version | `SetNewMajorVersion` | none |
| Set the previous steady state to superseded | `SetPreviouslyApprovedToSuperseded` | none |
| Delete minor versions | `DeleteMinorVersions` | none |
| Delete minor versions except Planned | `DeleteMinorVersionsExceptPlanned` | none |
| Delete annotation comments on latest version and minor versions | `DeleteAnnotateComments` | none |
| Set CrossLink binding to explicit version | `SetCrossLinkBinding` | none |
| Supersede existing Read & Understood tasks | `SupercedeExistingReadAndUnderstandTasks` | none |
| Obsolete existing Read & Understood tasks | `ObsoleteExistingReadAndUnderstandTasks` | none |

`SupercedeExistingReadAndUnderstandTasks` is spelled with a `c`. `SetPreviouslyApprovedToSuperseded`
needs a state with the Superseded state type in the lifecycle.

### Set a field from a formula

```xml
<action type="CHECK_ENTRY_ACTION">
  <EntryAction type="SetFieldFromFormula" property="Document.due_date__c" expression="today()" treatBlankAsZero="false" errorHandlingType="smartErrorHandling" />
</action>
```

| Attribute | Rule |
|---|---|
| `property` | required. `Document.<field_name>`, an editable document field. System fields such as `created_by__v` and `document_creation_date__v` are not allowed |
| `expression` | required. The formula, as an attribute of `<EntryAction>`, not an `<expression>` element. Fields are `Document.<field_name>`. String literals are written with `&quot;`. The result type matches the field |
| `treatBlankAsZero` | optional, `true` or `false`, default `false`. With `true` a blank Number counts as zero |
| `errorHandlingType` | required. `strictErrorHandling` or `smartErrorHandling`. Leaving it out returns `GEN-EALT-UE-801: Unknown error occurred` with no reason |

| Field type | Example `expression` |
|---|---|
| Yes/No | `true` |
| Date | `today()` |
| DateTime | `now()` |
| Number | `Document.<number_field> + 1` |
| Text | `&quot;abc&quot;` |
| Picklist | `&quot;<picklist_value_name>&quot;` |
| Object reference | `null`, the only accepted value, which clears the field |

### Set a date field to today, or clear a field

```xml
<action type="CHECK_ENTRY_ACTION"><EntryAction type="SetPropertyToCurrentDateIfNull" property="Document.reviewed_at__c" /></action>
<action type="CHECK_ENTRY_ACTION"><EntryAction type="SetPropertyToNull" property="Document.summary__c" /></action>
```

`property` is required on both, written `Document.<field_name>`. `SetPropertyToNull` clears the
field when the document enters the state.

### Send a notification

```xml
<action type="CHECK_ENTRY_ACTION">
  <EntryAction type="SendANotification" notificationTemplateName="baseapproved__c" notificationUserIds="admin@example.com" notificationGroupIds="all_internal_users__v" notificationRoleIds="owner__v" />
</action>
```

- `notificationTemplateName` is required and is the bare template name, with no
  `Notificationtemplate.` prefix. The template must exist.
- `notificationUserIds`, `notificationGroupIds` and `notificationRoleIds` are optional attributes,
  each a comma-separated list. The names end in `Ids` and the values are names. Each user and
  group must exist, and each role must exist on the lifecycle and be active.
- Do not use the object lifecycle shape here (`LIFECYCLE_NOTIFICATION_ENTRY_ACTION`, a prefixed
  template key, recipients as child elements).

### Start a workflow

```xml
<action type="documentLifecycleEntryAction.all.runWorkflow" objectWorkflow="Objectworkflow.publish_review__c" />
```

`objectWorkflow` is required and carries the `Objectworkflow.` prefix. The workflow must be active,
belong to this document lifecycle, and have "Allow auto-start from entry action" selected. Check
that before deploying, or tell the user it is unchecked: without it the deploy fails with
`WFL-FMODS-ONA-11934`. The action does not run when the document enters the state because a
workflow was cancelled.

### Change the state of a referencing record

```xml
<action type="documentLifecycleEntryAction.all.updateReferencingObjectState">
  <relationshipField>Object.product_complaint__c.document__c</relationshipField>
  <state>Objectlifecycle.product_complaint_lifecycle__c.in_review__c</state>
</action>
```

Both elements are required and keep their prefix. `<relationshipField>` is an active Object field
that references documents, `Object.<object_name>.<field_name>`. `<state>` is
`Objectlifecycle.<object_lifecycle_name>.<object_state_name>`, a state of one of that object's
lifecycles. The action updates up to 1,000 related records.

### Generate a signature page, delete annotations, Microsoft Office actions

```xml
<action type="documentLifecycleEntryAction.all.generateSignaturePage" />
<action type="documentLifecycleEventAction.all.deleteAnnotationsAction" />
<action type="documentLifecycleEntryAction.all.checkOutEntryActionTypeName"><actionLabel>Check out to Microsoft Office</actionLabel><notificationCondition>always</notificationCondition></action>
```

- Generate Signature Page: write it with no attributes. Vault adds `public_key` and
  `action_label` itself. On actions you read back and resend, keep them as they came.
- `deleteAnnotationsAction` takes no attributes or children. It deletes annotation comments on the
  current version only; `DeleteAnnotateComments` also deletes them on every other minor version in
  the same major version. Deleted annotations cannot be recovered. If the ask says only "delete
  annotations", ask which of the two the user means.
- The three Microsoft Office actions need `<notificationCondition>`: `always`, `failure` or `never`
  (`GEN-FMODS-II-1222` otherwise).
- On the three Microsoft Office actions only, always write `<actionLabel>`: the user's label, or
  else the Admin UI name (`Check out to Microsoft Office`, `Check in from Microsoft Office`,
  `Cancel editing in Microsoft Office`). Vault accepts the action without it and leaves the label
  blank, so a deploy that succeeds is not proof. Every other action takes only the fields in its
  own row above.
- Do not write `<publicKey />` or `<key>` on a new Office action, Vault generates both. On actions
  you read back and resend, keep them as they came.
- The three Microsoft Office actions need Collaborative Authoring with Microsoft Office to show
  Verified in Admin > Settings > Checkout Settings, and they work on DOCX, XLSX, XLSM and PPTX
  files only. The deploy checks neither. Before writing one, read Checkout Settings on the target
  Vault (the config skill has the call). If the status isn't in the answer, ask the user. If it
  isn't Verified, say so and let the user decide whether to go ahead.

## The rule condition

The optional `<expression>` directly under `<rule>` is the condition for the rule's actions.

```xml
<rule>
  <expression operator="ne">
    <expression operator="field" type="number"><value>Document.minor_version_number__v</value></expression>
    <expression operator="value" type="number"><value>0</value></expression>
  </expression>
  <actions>
    <action type="CHECK_ENTRY_ACTION"><EntryAction type="SetNewMajorVersion" /></action>
  </actions>
</rule>
```

- A `field` is `Document.<field_name>` and must exist. `type` is required on `field` and `value`,
  lowercase, and never written on the operator node. Picklist and reference fields are `string`.
  The two leaves carry the same `type` (`OLC-FMODS-II-12504` otherwise).
- A picklist or reference value is its name, not its label (`low__c`).
- Leave `qualifier` out.

| Operators | Children | Field type |
|---|---|---|
| `eq`, `ne` | one `field`, one `value` | any |
| `gt`, `gte`, `lt`, `lte` | one `field`, one `value` | number only |
| `startsWith` | one `field`, one `value` | text |
| `in`, `notIn` | one `field`, then one `value` per listed value | any |
| `isBlank`, `isNotBlank` | one `field` | any |
| `nextDays`, `nextWeeks`, `nextMonths`, `nextYears`, `lastDays`, `lastWeeks`, `lastMonths`, `lastYears`, `notLastDays`, `notLastWeeks`, `notLastMonths`, `notLastYears` | a `date` or `datetime` field and a `number` value | date, datetime |
| `allEquals`, `atLeastOneEquals` | a `field`, then one `value` per listed value. The whole condition, never inside `and` | |
| `and` | two or more of the comparison rows above. Never another `and`, never a bare `field` or `value` | |

Vault enforces the field type for these operators (`OLC-FMODS-II-12503`). `or` and `between` are
rejected with `OLC-FMODS-II-1044`.

With `formulaConditionType="true"` on `<rule>`, `<expression>` holds formula text, for example
`<expression>Document.minor_version_number__v &gt; 0</expression>`. Fields keep the `Document.`
prefix, and the formula returns a Yes/No value.

## Complete example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rules>
  <rule>
    <actions>
      <action type="CHECK_ENTRY_ACTION">
        <EntryAction type="SetFieldFromFormula" property="Document.due_date__c" expression="today()" treatBlankAsZero="false" errorHandlingType="smartErrorHandling" />
      </action>
      <action type="CHECK_ENTRY_ACTION">
        <EntryAction type="SendANotification" notificationTemplateName="baseapproved__c" notificationRoleIds="owner__v" />
      </action>
    </actions>
  </rule>
</rules>
```

## Errors that name the cause

| Vault returns | Cause |
|---|---|
| `GEN-FMODS-II-1088` | `entry_action` on `planned__v` |
| `OLC-FMODS-II-12511` | a rule without actions |
| `OLC-FMODS-II-12598` | an action `type` Vault does not know |
| `GEN-EALT-UE-801`, status `EXCEPTION`, no reason | `SetFieldFromFormula` without `errorHandlingType`. Check that first |
| `GEN-FMODS-II-1023` | a `SetFieldFromFormula` field that is not an editable document field; a picklist value or a role that does not exist; a `<state>` that is not on a lifecycle of that object |
| `GEN-FMODS-II-1158` | a formula result type that does not match the field |
| `GEN-FMODS-II-1035` | a notification template, user or group that does not exist; a `<relationshipField>` that does not reference documents; a formula condition with an unknown field |
| `WFL-FMODS-ONA-11934` | a workflow without auto-start from entry action selected |
| `DLC-FMODS-II-12509` | a condition on a field that does not exist |
| `OLC-FMODS-II-12506`, `OLC-FMODS-II-12508` | an `and` inside an `and`, or a bulk operator inside `and` |
| `OLC-FMODS-II-12507` | `and` with one operand |
| `GEN-FMODS-II-1245` | a formula condition that does not return Yes/No |
| `GEN-FMODS-II-1009` | a value over 128,000 characters |

## After it runs

Retrieve the lifecycle again and read the state's `entry_action`. Vault drops comments and
indentation, re-cases formula function names (`AND(` comes back as `And(`), stores `&quot;` as `"`,
and adds generated keys to some actions. That is not a failure. A `SUCCESS` with the value
unchanged is the silent no-op in SKILL.md Step 7.

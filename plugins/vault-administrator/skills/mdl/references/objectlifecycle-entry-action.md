# Object Lifecycle Entry Actions: the `rule` XML

Read this before writing or changing an `Objectlifecyclestateentryaction`, the work Vault runs by
itself when a record enters an object lifecycle state: update a field, change the state of related
records, start or cancel a workflow, send a notification, change a referenced document's state.
The actions and their optional condition are XML in the component's `rule` attribute.

The safest starting point is an entry action that already exists. Retrieve the lifecycle (SKILL.md
Step 2), find one of the kind being asked for, and adapt it. Write one from the rules below only
when there is nothing to copy. For a document lifecycle read `doclifecycle-entry-action.md`
instead: the shapes differ, and `lifecycle-rule-xml-conventions.md` compares them.

Entry actions do not run on the initial state when a record is created. They run when a record
later moves back into that state. When the user means creation time, offer an
`Objectlifecycleevent` (below).

## Statement shape

```text
ALTER Objectlifecycle <lifecycle_name> (
   ADD Objectlifecyclestateentryaction <state_name>.<entry_action_name>(
      rule({
         <?xml version="1.0" encoding="UTF-8"?>
         <rule>
            <actions>
               <action type="objectLifecycleEntryAction.all.runWorkflow"
                       objectWorkflow="Objectworkflow.<workflow_name>" />
            </actions>
         </rule>
      }),
      order(1)
   )
);
```

- The name is `<state_name>.<entry_action_name>`, lowercase, ending in `__c`.
- `rule` is required, 32,000 characters at most. `order` is a whole number, 0 or greater. Write it
  explicitly. A `MODIFY` that leaves `order` out keeps the existing order.
- An entry action has no other attributes. Do not add `label` or `active`: Vault accepts them with
  a warning (`GEN-WADDS-ONA-1003`, "Unknown attributes"), ignores them, and creates the action.
- A literal `}` inside the XML is written `\}`, because `}` closes `rule({ ... })`.
- Change the rule of an existing entry action with `MODIFY Objectlifecyclestateentryaction
  <state_name>.<entry_action_name>(rule({...}))`. Remove one with `DROP Objectlifecyclestateentryaction
  <state_name>.<entry_action_name>`. A field that an entry action uses cannot be dropped until the
  entry action is removed.

In a workspace the entry action is declared inside the lifecycle's own `.mdl`, and its rule XML is
a flat file in the same folder:

```text
components/Objectlifecycle/<lifecycle_name>/
  <lifecycle_name>.mdl
  Objectlifecyclestateentryaction.<state_name>.<entry_action_name>.rule.xml
```

```text
   Objectlifecyclestateentryaction <state_name>.<entry_action_name>(
      rule(@Objectlifecyclestateentryaction.<state_name>.<entry_action_name>.rule.xml),
      order(1000)
   ),
```

There is no folder or `.mdl` per entry action. A folder
`Objectlifecyclestateentryaction/<state_name>.<entry_action_name>/` with its own `.mdl` and
`rule.xml` is not read: `vault config push --dry-run` reports no change and no error, and nothing
deploys.

## The `rule` document

```xml
<rule>
  <expression ... />
  <actions>
    <action type="...">
      ...
    </action>
  </actions>
</rule>
```

- `<rule>` holds exactly one `<actions>` with at least one `<action>`, and at most one
  `<expression>` before it. Nothing else is allowed under `<rule>`.
- The `<expression>` is the condition for running the rule's actions. A rule without one always
  runs. Every action in a conditional rule shares that condition.
- A rule may hold more than one `<action>`. Child elements of an `<action>` can be written in any
  order.

## Action types

Take the `type` from this table, chosen by what the requirement does. Do not compose one from the
English of the ask. The values are case-sensitive.

| Requirement | `<action type="...">` |
|---|---|
| Update a field on the record | `platform.all.updateRecordAction` |
| Update a field on a related record | `platform.all.updateRelatedRecordAction` |
| Change the state of related records, up to 1,000 | `objectLifecycleEntryAction.all.relatedRecordStateChange` |
| Change the state of related records in a background job, no limit | `objectLifecycleEntryAction.all.asyncRelatedRecordStateChange` |
| Start an object workflow on the record | `objectLifecycleEntryAction.all.runWorkflow` |
| Cancel an object workflow on the record | `objectLifecycleEntryAction.all.cancelWorkflow` |
| Send a notification | `LIFECYCLE_NOTIFICATION_ENTRY_ACTION` |
| Change the state of a document the record references | `objectLifecycleEntryAction.all.updateReferencedDocumentState` |
| Check sibling records before updating the parent | `objectLifecycleEntryAction.all.checkSiblingRecordsBeforeUpdat` |
| Make signature records obsolete | `objectLifecycleEntryAction.all.signatureValidationEntryAction` |

`LIFECYCLE_NOTIFICATION_ENTRY_ACTION` is the only upper-case type. `checkSiblingRecordsBeforeUpdat`
has no final `e`, and the full spelling is not a valid type.

An action that is named here or in a retrieved lifecycle but not defined in this file, such as
`objectLifecycleEntryAction.all.approveLegalHold` or `liftLegalHold`, has no documented attributes
or children. Do not invent them and do not infer them from a documented action. Retrieve a
lifecycle from a Vault that already has the action and adapt its `rule`, or send the user to
Admin > Configuration > Object Lifecycles > the state > Entry Actions, and say which was chosen.
Say what the skill can write today instead (field updates, related state changes, notifications,
workflows), and afterwards offer to write down what the retrieved action looks like, so it can be
added to this reference.

## Update a field on the record

```xml
<action type="platform.all.updateRecordAction">
  <targetField>Object.equipment_request__c.return_date__c</targetField>
  <updateType>formula_builder</updateType>
  <expression>Today()</expression>
</action>
```

| Element | Holds |
|---|---|
| `<targetField>` | required. `Object.<object_name>.<field_name>`, a field of the lifecycle's object that is editable. System fields such as `state__v` and `created_by__v` are not |
| `<updateType>` | required. `formula_builder`, `yes_no_field` or `picklist`. It decides which element below is needed |
| `<expression>` | required with `formula_builder`. A formula such as `Today()`, `Now()`, `null`, `5`, `"text"` or `true`, whose result type matches the target field |
| `<value>` | required with `yes_no_field`. `true` or `false`, lowercase. The target is a Yes/No field |
| `<values>` | required with `picklist`. One `<value>` per picklist value, written `Picklist.<picklist_name>.<value_name>`. One value for a single-value picklist, no duplicates for a multi-value one |

`<updateType>` follows the target field's type: `yes_no_field` for a Yes/No field, `picklist` for a
Picklist field, `formula_builder` with a formula of the same data type for the others (Boolean,
Date, DateTime, LongText, Number, Object, RichText, String). A Date target is never `yes_no_field`
or `picklist`. Text literals in a formula are in double quotes.

```xml
<action type="platform.all.updateRecordAction">
  <targetField>Object.equipment_request__c.equipment_type__c</targetField>
  <updateType>picklist</updateType>
  <values>
    <value>Picklist.equipment_type__c.other__c</value>
  </values>
</action>
```

## Update a field on a related record

Same `<updateType>`, `<expression>`, `<value>` and `<values>` as above, with two more elements:

| Element | Holds |
|---|---|
| `<relationshipField>` | required. The relationship field, `Object.<object_name>.<field_name>` |
| `<direction>` | required. `OUTBOUND`: the relationship field belongs to the lifecycle's object. `INBOUND`: the field references the lifecycle's object. `JOIN`: a Join (many-to-many) relationship |
| `<targetField>` | required. The field on the related object, editable. DateTime targets are not supported |

```xml
<action type="platform.all.updateRelatedRecordAction">
  <relationshipField>Object.equipment_request__c.parent_request__c</relationshipField>
  <direction>OUTBOUND</direction>
  <targetField>Object.equipment_request__c.urgent__c</targetField>
  <updateType>yes_no_field</updateType>
  <value>true</value>
</action>
```

This action stops at 1,000 related records.

## Change the state of related records

Both types take the same elements. Choose the asynchronous one when the requirement implies more
than 1,000 related records, and say why: the synchronous one updates up to 1,000. The asynchronous
action runs as a background job, shows under Admin > Operations > Job Status, and skips records
that error.

| Element | Holds |
|---|---|
| `<relationshipField>` | required. An Object reference field, `Object.<object_name>.<field_name>` |
| `<targetLifecycle>` | required. The state to move the related records to, three parts: `Objectlifecycle.<lifecycle_name>.<state_name>`. Despite the name, the value includes the state. The lifecycle must be associated with the related object |
| `<direction>` | `INBOUND`, `OUTBOUND` or `JOIN`. It defaults to `INBOUND`; write it anyway. `JOIN` needs a Join relationship |
| `<relatedRecordCriteriaSection>` | optional. Limits which related records change state, by their current state. Holds both children below |
| `<relatedRecordCriteriaOperator>` | `include`: change records in the listed states. `exclude`: change records not in them |
| `<relatedRecordLifecycleStates>` | one `<value>` per state, written `<lifecycle_name>.<state_name>` with no component prefix, unlike `<targetLifecycle>`. No duplicates |

```xml
<action type="objectLifecycleEntryAction.all.asyncRelatedRecordStateChange">
  <relationshipField>Object.equipment_request__c.parent_request__c</relationshipField>
  <targetLifecycle>Objectlifecycle.equipment_request_lifecycle__c.draft_state__c</targetLifecycle>
  <direction>INBOUND</direction>
  <relatedRecordCriteriaSection>
    <relatedRecordCriteriaOperator>exclude</relatedRecordCriteriaOperator>
    <relatedRecordLifecycleStates>
      <value>equipment_request_lifecycle__c.cancelled_state__c</value>
    </relatedRecordLifecycleStates>
  </relatedRecordCriteriaSection>
</action>
```

`<relatedRecordCriteriaSection>` is the only way to narrow which related records change state. The
rule's `<expression>` is a condition on the record entering the state, not on the related records,
so do not use it, an `and` node, or an entry criteria filter for this.

## Start or cancel a workflow

```xml
<action type="objectLifecycleEntryAction.all.runWorkflow"
        objectWorkflow="Objectworkflow.request_followup__c" />
```

`objectWorkflow` is required and carries the `Objectworkflow.` prefix. For `runWorkflow` the
workflow must be active, belong to the same lifecycle, and have "Allow auto-start from entry action
and event action" selected. Check that before deploying, or tell the user it is unchecked: without
it the deploy fails with `WFL-FADDS-ONA-11900`. `cancelWorkflow` takes the same attribute, and its
workflow must be active and in the same lifecycle; auto-start is not required.

## Send a notification

```xml
<action type="LIFECYCLE_NOTIFICATION_ENTRY_ACTION"
        notificationTemplateKey="Notificationtemplate.request_rejected__c">
  <notificationGroupIds>vault_owners__v</notificationGroupIds>
  <notificationRoleIds>owner__v,editor__v</notificationRoleIds>
</action>
```

- `notificationTemplateKey` is required and carries the `Notificationtemplate.` prefix. The
  template must exist.
- Recipients are child elements: `<notificationUserIds>`, `<notificationGroupIds>`,
  `<notificationRoleIds>`, each a comma-separated list. Include at least one.
- The element names end in `Ids` and the values are names. Every recipient must exist, and a role
  must exist on the lifecycle.

## Change a referenced document's state

```xml
<action type="objectLifecycleEntryAction.all.updateReferencedDocumentState">
  <relationshipField>Object.equipment_request__c.reference_document__c</relationshipField>
  <stateType>base:general:starting</stateType>
  <skipDocument>true</skipDocument>
</action>
```

| Element | Holds |
|---|---|
| `<relationshipField>` | required. The Object field on the record that references documents |
| `<stateType>` | required. The document lifecycle state type, colon delimited: `<application>:<category>:<key>` |
| `<skipDocument>` | optional, `true` or `false`. The Admin option "Skip change state if document version is not found". It prevents an error when several records reference the same document, by skipping the action when the document is already in a steady state |

## Check sibling records

Before the record updates its parent, checks that the sibling records are in the required states.

```xml
<action type="objectLifecycleEntryAction.all.checkSiblingRecordsBeforeUpdat">
  <siblingStateOperator>all_records_in</siblingStateOperator>
  <siblingStateLifecycleState>Objectlifecycle.equipment_request_lifecycle__c.approved_state__c,Objectlifecycle.equipment_request_lifecycle__c.fulfilled_state__c</siblingStateLifecycleState>
  <targetObjectField>Object.equipment_request__c.parent_request__c</targetObjectField>
  <targetObjectLifecycleState>Objectlifecycle.equipment_request_lifecycle__c.draft_state__c</targetObjectLifecycleState>
</action>
```

All four elements are required. `<siblingStateOperator>` is `all_records_in`, the only value.
`<siblingStateLifecycleState>` is a comma-separated list of `Objectlifecycle.<lifecycle>.<state>`
keys. `<targetObjectField>` is the Object field that references the parent, and
`<targetObjectLifecycleState>` is the state the parent moves to.

## Make signature records obsolete

When the record enters the state, every signature record whose type is not listed is made
obsolete. The object must have signatures enabled (`OLC-FADDS-ONA-12752` otherwise).

```xml
<action type="objectLifecycleEntryAction.all.signatureValidationEntryAction">
  <signatureTypes>
    <signatureType>author__c</signatureType>
    <signatureType>approver__c</signatureType>
  </signatureTypes>
</action>
```

`<signatureTypes>` is required and holds one `<signatureType>` per type to keep, each a value of
the signature object's `signature_type__sys` picklist.

## The rule condition

The optional `<expression>` directly under `<rule>` is a tree of comparison nodes over fields of
the lifecycle's own object:

```xml
<rule>
  <expression operator="eq">
    <expression operator="field" type="string"><value>Object.equipment_request__c.equipment_type__c</value></expression>
    <expression operator="value" type="string"><value>laptop__c</value></expression>
  </expression>
  <actions>
    <action type="platform.all.updateRecordAction">
      <targetField>Object.equipment_request__c.return_date__c</targetField>
      <updateType>formula_builder</updateType>
      <expression>Today()</expression>
    </action>
    <action type="objectLifecycleEntryAction.all.runWorkflow"
            objectWorkflow="Objectworkflow.request_followup__c" />
  </actions>
</rule>
```

- `type` goes only on the `field` and `value` leaves, lowercase, never on `eq`, `isBlank`, `and` or
  any other operator. A `value`'s `type` matches its `field`'s, except under a relative-date
  operator, where the value is a `number`.
- A `field` is `Object.<object_name>.<field_name>`, a field of the lifecycle's own object. A
  condition on another object's field fails with `OLC-FADDS-II-12509`.
- A leaf holds exactly one `<value>`. A comparison node holds only `<expression>` children.
- `qualifier="veeva.ecm.common.care.condition.metadata.field"` is optional on a comparison node
  whose operand is a field, and is never written on `and`. `<expression>` takes no other
  attributes.

| Field type | `type` | Operators allowed |
|---|---|---|
| Text | `string` | `eq`, `ne`, `startsWith`, `isBlank`, `isNotBlank` |
| Picklist, single or multi-value | `string` | `in`, `eq`, `ne`, `isBlank`, `isNotBlank` |
| Object reference | `string` | `in`, `eq`, `ne`, `isBlank`, `isNotBlank` |
| Number | `number` | `eq`, `ne`, `gt`, `lt`, `isBlank`, `isNotBlank` |
| Yes/No (Boolean) | `boolean` | `eq`, `isBlank`, `isNotBlank` |
| Date, DateTime | `date`, `datetime` | the relative-date operators, `isBlank`, `isNotBlank` |
| Long Text, Rich Text | `string` | `isBlank`, `isNotBlank` |

The relative-date operators are `nextDays`, `nextWeeks`, `nextMonths`, `nextYears`, `lastDays`,
`lastWeeks`, `lastMonths`, `lastYears`, `notLastDays`, `notLastWeeks`, `notLastMonths` and
`notLastYears`. Vault enforces this table: an operator the field type does not accept fails with
`OLC-FADDS-II-12517`, and the message lists the valid ones.

| Operator | Children |
|---|---|
| `eq`, `ne`, `startsWith`, `gt`, `lt` | one `field`, one `value` |
| `in` | one `field`, one or more `value` |
| `isBlank`, `isNotBlank` | one `field`, no `value` |
| relative-date operators | one `field` (`date` or `datetime`), one `value` with `type="number"` |
| `and` | two or more comparison nodes. Never another `and` |

Values:

- Picklist: the value name (`laptop__c`), not the label, and with no `Picklist.` prefix.
- Yes/No: `true` or `false`, lowercase. There is no `ne`: test for false with `eq` and `false`.
- Object reference, for `eq`, `ne` and `in`: the id of an existing record, `type="string"`. Vault
  accepts the id and stores the record's display name, so a pushed workspace that holds the id
  shows as changed until it is pulled.
- `or` is rejected with `OLC-FADDS-II-1044`.

A formula condition sets `formulaConditionType="true"` on `<rule>`, and `<expression>` then holds
formula text. The formula returns a Yes/No value and names fields by bare API name, without the
`Object.` prefix:

```xml
<rule formulaConditionType="true">
  <expression>NOT(ISBLANK(name__v))</expression>
  <actions>
    <action type="objectLifecycleEntryAction.all.runWorkflow"
            objectWorkflow="Objectworkflow.request_followup__c" />
  </actions>
</rule>
```

In XML text write `<` as `&lt;`, `>` as `&gt;` and `&` as `&amp;`.

## Actions when a record is created

An `Objectlifecycleevent` runs a rule when a record is created. The rule XML has the same shape as
an entry action's.

```text
ALTER Objectlifecycle <lifecycle_name> (
   ADD Objectlifecycleevent <event_component_name>(
      event('create_record'),
      rule({
         <rule>
            <actions>
               <action type="platform.all.updateRecordAction">
                  <targetField>Object.<object_name>.<field_name></targetField>
                  <updateType>formula_builder</updateType>
                  <expression>true</expression>
               </action>
            </actions>
         </rule>
      }),
      order(0)
   )
);
```

- `event`, `rule` and `order` are all required. `event` is `create_record`, lowercase, the only
  value. Leaving `order` out fails with `GEN-FADDS-PR-1006`.
- An event has no `label` or `active`; Vault warns and ignores them, as for an entry action.
- An event rule takes `platform.all.updateRecordAction` with `formula_builder` or `picklist`, and
  `objectLifecycleEntryAction.all.runWorkflow`. `yes_no_field` is not available in an event: write
  a Yes/No value as `formula_builder` with `<expression>true</expression>`.
- Cancel workflow, notification, related-record, referenced-document and sibling-record actions
  are not available in an event rule (`OLC-FALT-II-12598`).
- A condition and more than one action are allowed. Remove an event with
  `DROP Objectlifecycleevent <event_component_name>`.

## Errors that name the cause

| Vault returns | Cause |
|---|---|
| `GEN-WADDS-ONA-1003`, status `WARNING`, component created | `label` or `active` on an entry action or event |
| `OLC-FADDS-II-12511` | a rule with no `<action>` |
| `WFL-FADDS-II-11404` | an Update Field formula whose result type differs from the target field's |
| `WFL-FADDS-II-11402` | an Update Field target that cannot be edited, such as `state__v` |
| `WFL-FADDS-II-11410` | `yes_no_field` on a field that is not Yes/No, or `picklist` on a field that is not a Picklist |
| `GEN-FADDS-II-1041` | two `<value>` entries for a single-value picklist |
| `GEN-FADDS-II-1063` | a duplicate value in a multi-value picklist or in `<relatedRecordLifecycleStates>` |
| `GEN-FADDS-II-1080` | a `<targetLifecycle>` that is not associated with the related object |
| `WFL-FADDS-ONA-11900` | Run Workflow on a workflow without auto-start from entry action selected |
| `OWF-FADDS-II-36062` | Run Workflow on an inactive workflow |
| `OLC-FADDS-II-1023` | a notification with no recipient, or with a role, template or user that does not exist |
| `OLC-FADDS-II-12517` | an operator the field type does not accept |
| `OLC-FADDS-II-12506`, `OLC-FADDS-II-12508` | an `and` inside an `and` |
| `GEN-FADDS-II-1009` | a `rule` over 32,000 characters |

## After it runs

Retrieve the lifecycle again and find the entry action. The rule comes back on one line, with
child elements in a different order and formula function names re-cased (`NOT(ISBLANK(name__v))`
as `Not(IsBlank(name__v))`). That is how Vault stores it and is not a failure. A `SUCCESS` with the
entry action missing or unchanged is the silent no-op in SKILL.md Step 7.

# Lifecycle Rule XML: Object and Document Conventions

Read this with any of the lifecycle rule references. Entry criteria, entry actions and user
actions exist on object lifecycles and on document lifecycles, and the two XML families look alike
and differ in a dozen small ways. Most rejected statements are one family's convention written
into the other's XML. Each row below is taken from the reference file for that area, and that file
has the detail:

| Area | Object lifecycle | Document lifecycle |
|---|---|---|
| Entry criteria | `objectlifecycle-entry-criteria.md` | `doclifecycle-entry-criteria.md` |
| Entry actions | `objectlifecycle-entry-action.md` | `doclifecycle-entry-action.md` |
| User actions | `objectlifecycle-user-action.md` | `doclifecycle-user-action.md` |

## Where each rule lives

| | Object lifecycle | Document lifecycle |
|---|---|---|
| Entry criteria | Component `Objectlifecyclestateentrycriterion <state>.<name>`: `rule` (32,000 characters at most), `order` | Attribute `entry_criteria` on `Doclifecyclestate` (128,000 at most). No separate component |
| Entry actions | Component `Objectlifecyclestateentryaction <state>.<name>`: `rule`, `order` | Attribute `entry_action` on `Doclifecyclestate` (128,000 at most). No separate component |
| User actions | Component `Objectlifecyclestateuseraction <state>.<name>`: `label` (required, 60 at most), `rule`, `order` (required), `keyboard_shortcut` | Attribute `user_action` on `Doclifecyclestate` (128,000 at most). No separate component: `ADD Doclifecyclestateuseraction` returns a `WARNING` (unknown sub-component) and deploys nothing |
| Actions on record creation | `Objectlifecycleevent` with `event('create_record')` | none |
| Adding one more | `ADD` a new named component | The attribute replaces the whole value: resend every existing rule with the new one. `entry_criteria()`, `entry_action()` or `user_action()`, or `<rules/>`, clears it |
| Planned state | not applicable | `planned__v` rejects `entry_criteria` and `entry_action` (`GEN-FMODS-II-1088`) and cannot be a user action's `newState` |
| New state | not applicable | `ADD Doclifecyclestate` needs `active` (`GEN-FADDS-PR-1006` without it) as well as `label` and `order`. The XML attribute can be set in the same statement |
| Workspace push | A rule is its own component, so a push touches only what changed | The push deploys the lifecycle with `RECREATE`, which resets any attribute the state block does not state (a `description` left out is reset to empty). Copy the state's existing block from the pulled `.mdl` and edit only the one line and its sidecar file |

A document state block in a pulled `.mdl` holds `label`, `active`, `description`, `order`,
`cancel_state`, `skip_cancel_state`, `skip_entry_actions_cancel_state`, `entry_criteria`,
`entry_action`, `user_action` and `security_settings`. Never write one from memory.

## Sidecar files in a workspace

The rule XML is a flat file beside the lifecycle's `.mdl`, one folder per lifecycle:

```text
components/Objectlifecycle/<lifecycle>/
  <lifecycle>.mdl
  Objectlifecyclestateentrycriterion.<state>.<name>.rule.xml
  Objectlifecyclestateentryaction.<state>.<name>.rule.xml
  Objectlifecyclestateuseraction.<state>.<name>.rule.xml

components/Doclifecycle/<lifecycle>/
  <lifecycle>.mdl
  Doclifecyclestate.<state>.entry_criteria.xml
  Doclifecyclestate.<state>.entry_action.xml
  Doclifecyclestate.<state>.user_action.xml
```

The `.mdl` points at the file with `@`: `rule(@Objectlifecyclestateuseraction.<state>.<name>.rule.xml)`
or `user_action(@Doclifecyclestate.<state>.user_action.xml)`. Do not create a folder per component
or per state. It is not read: `vault config push --dry-run` reports no change and no error, and
nothing deploys.

## Root and grouping

| | Object lifecycle | Document lifecycle |
|---|---|---|
| Root | `<rule>`, one rule per component | `<rules>` holding one or more `<rule>` |
| Several checks or actions | several `<action>` in one `<actions>`, or several components | several `<action>` in `<actions>`, several `<rule>` in `<rules>` |
| `order` | on the component | none in the XML. Rules and actions apply in the order written |
| User actions per rule | exactly one `<action>`. A second is accepted at deploy and is not supported | several `<action>` allowed |
| Rule-level condition | optional `<expression>` under `<rule>`; `formulaConditionType="true"` for formula text | the same |

Object user actions whose `order` falls in the same thousand-block (1000 to 1999, 2000 to 2999)
form one rule and must share the same condition. A conflicting condition in one block fails with
`OLC-FALT-II-12009` from `ALTER` and `OLC-FREC-II-12009` from `RECREATE`, which is what a
workspace push sends. `objectlifecycle-user-action.md` has the compatibility table.

## References and prefixes

| Thing | Object lifecycle XML | Document lifecycle XML |
|---|---|---|
| A field of the record or document | `Object.<object>.<field>`, three parts | `Document.<field>`, two parts, lowercase |
| A field inside a formula | bare API name (`needed_by__c`). The `Object.x.y` form fails with `GEN-FADDS-II-1035` | `Document.<field>`, prefix required. A bare name fails with `GEN-FMODS-II-1035` |
| Workflow | `objectWorkflow="Objectworkflow.<name>"` on entry actions and user actions | entry action: `objectWorkflow="Objectworkflow.<name>"`. User action: `workflowKey="<name>"`, bare, plus `flowType="object"` |
| Notification template | `notificationTemplateKey="Notificationtemplate.<name>"` | `notificationTemplateName="<name>"`, bare, on `<EntryAction type="SendANotification">` |
| Notification recipients | child elements `<notificationUserIds>`, `<notificationGroupIds>`, `<notificationRoleIds>`, comma-separated names | attributes `notificationUserIds`, `notificationGroupIds`, `notificationRoleIds` on `<EntryAction>`, comma-separated names |
| Target state of a state change | `transitionState="Objectlifecyclestate.<state>"` | `newState="<state>"`, bare, on `<UserAction>`. Not `planned__v` |
| Web Action | `customAction="Link.<name>"` | `customActionKey="<name>"`, bare |
| State in a related-record action | `Objectlifecycle.<lifecycle>.<state>` | `Objectlifecycle.<lifecycle>.<state>` (Update Referencing Object State) |
| Picklist value written by an action | `Picklist.<picklist>.<value>` | a formula string, `"<value>"` |
| Picklist value in a condition | the value name (`laptop__c`), never the label | the value name (`high__c`), never the label |

Recipient names end in `Ids` and hold names, not ids. Each one must exist, and a role must exist
on the lifecycle.

## Wrapper and flat action shapes

| | Object lifecycle | Document lifecycle |
|---|---|---|
| Entry criteria | `<action type="...">` with the check inline. No wrapper | Wrapper `<action type="CHECK_ENTRY_CRITERIA"><EntryCriterion type="...">` for Field, Content, Relationship, Rendition and Version Binding. Formula, Checked out and Document Readiness are flat types |
| Entry actions | flat `<action type="...">` with child elements | Wrapper `<action type="CHECK_ENTRY_ACTION"><EntryAction type="..." />` for the built-in actions. Run Workflow, Update Referencing Object State and the other dotted types are flat |
| User actions | flat `<action type="LIFECYCLE_STATE_CHANGE_ACTION" transitionState="..." />` and its siblings | Wrapper `<action type="CHECK_USER_ACTION"><UserAction actionType="StateChange" ... />` for Change State, Run Workflow and Web Action. An Application Action is a flat dotted type with no `<UserAction>` child |
| Case | `type` literals are case-sensitive. `LIFECYCLE_NOTIFICATION_ENTRY_ACTION` is the only upper-case entry action type | `actionType`, `<EntryCriterion type>` and `<EntryAction type>` are case-sensitive. A lower-case `actionType` returns `GEN-EALT-UE-801` with no reason |

Object lifecycle rules never use the `CHECK_...` wrappers.

## Conditions

Common to every area:

- A condition is a tree of `<expression operator="...">` elements.
- `type` is written only on the `field` and `value` leaves, never on the operator, and it is
  lowercase: `string`, `number`, `date`, `datetime`, `boolean`. Picklist and reference fields are
  `string`.
- `and` takes two or more comparison operands and never nests. `or` and `between` are rejected.
- A formula condition sets `formulaConditionType="true"` on `<rule>`, and `<expression>` then holds
  formula text.
- In XML text `<`, `>` and `&` are escaped. Inside `rule({ ... })` or an attribute's `({ ... })` a
  literal `}` is written `\}`.

The optional `<expression>` directly under `<rule>` decides whether the rule's actions apply. It is
not the check inside a Field criterion or a Formula criterion. Do not confuse the two.

| Difference | Object lifecycle | Document lifecycle |
|---|---|---|
| `and` inside the check of an entry criterion | not supported in a Field action | accepted by Vault in a Field condition, but do not rely on it. One `<action>` per check, or a Formula criterion |
| `and` with one operand | not stated | rejected, `OLC-FMODS-II-12507` |
| Operators by field type | no `notIn`, `gte` or `lte` | `notIn`, `gte` and `lte` accepted. Number: `eq ne gt gte lt lte in notIn isBlank isNotBlank`. Date: `eq ne lastDays nextDays in notIn isBlank isNotBlank`. DateTime: `eq ne isBlank isNotBlank` |
| Boolean operators | `eq`, `isBlank`, `isNotBlank`. No `ne`: test false with `eq` and `false` | entry criteria Field condition: `eq`, `ne`, `isBlank`, `isNotBlank` |
| Relative-date operators | all twelve (`next...`, `last...`, `notLast...`) | entry criteria Field condition: `lastDays` and `nextDays` only, on Date fields. Entry actions: all twelve, plus `allEquals` and `atLeastOneEquals` |
| Operator wrong for the field type | enforced, `OLC-FADDS-II-12517` | entry criteria: not enforced, so follow the menu anyway. Entry actions and user actions: enforced, `OLC-FMODS-II-12503` |
| Bulk operators | none | `allEquals` and `atLeastOneEquals` as the whole condition, never inside `and`. Entry actions only |
| `qualifier` on a comparison operator | optional | not needed. Leave it out |
| Second `<expression>` under one `<rule>` | entry criteria: rejected, `GEN-FADDS-402` | not rejected. Write one |
| `Document.status__v` | not applicable | works in a user action rule condition. In an entry criteria Field condition it returns `GEN-EALT-UE-801` with no reason |

Look a field up by its API name, not its label. On a document the field labelled Last Modified Date
is `version_modified_date__v`, and `Document.modified_date__v` is rejected with `DLC-FADDS-II-12509`
from a push or `DLC-FMODS-II-12509` from `ALTER`, which fails the whole lifecycle deploy. Document
field names come from the document properties metadata (`GET /metadata/objects/documents/properties`).

## Keys

| | Object lifecycle | Document lifecycle |
|---|---|---|
| Entry criterion keys | Never authored. Vault adds them on read-back | `CHECK_ENTRY_CRITERIA` and Document Readiness: optional `actionPublicKey`, unique across all rules of the state. Formula: no key. Checked out: a `<publicKey>` element, required |
| Key format | lowercase letters, digits and underscores, ending `__c` (`OLC-FALT-II-12771` otherwise) | the same. A duplicate returns `GEN-FALT-II-1063` |
| User action key | the component name | `publicKey` on `<UserAction>`. Vault generates one from the label when it is left out (`Approve Now` becomes `approve_now__c`). Duplicates are accepted, so keep them distinct |
| Entry action keys | none | Generate Signature Page: write no attributes, Vault adds `public_key` and `action_label`. The three Microsoft Office actions: always write the `<actionLabel>` element, Vault leaves the label blank without it, and adds `<publicKey />` and a `<key>` itself |

## What comes back on a read

Vault stores the XML re-serialized, so a difference on read-back is expected and is not a failure:

- Whitespace and comments are dropped and child elements can change order.
- Formula function names are re-cased: `NOT(ISBLANK(x))` comes back as `Not(IsBlank(x))`.
- Generated keys are added. `formulaConditionType="false"` and `countryFlagKey="UNDEFINED"` are
  dropped.
- A Web Action user action's `label` on a document is replaced by the Link's label.

Function names are case-sensitive in formulas, so write them the way the Vault formula reference
shows them. A formula Vault cannot parse fails the whole lifecycle statement.

## Behavior to state, not to fix

- Object entry actions do not run on the initial state when a record is created. They run when a
  record later moves back into that state. Work at creation time is an `Objectlifecycleevent`.
- A document Change State user action enforces the target state's entry criteria and entry actions.
- The Check Sibling Records type is spelled `objectLifecycleEntryAction.all.checkSiblingRecordsBeforeUpdat`,
  with no final `e`. The longer spelling is not valid.
- The document Delete Annotations type is `documentLifecycleEventAction.all.deleteAnnotationsAction`:
  `EventAction`, not `EntryAction`.

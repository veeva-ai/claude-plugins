# Object Lifecycle User Actions: the `rule` XML

Read this before writing or changing an `Objectlifecyclestateuseraction`, a button that shows on
records in one state of an object lifecycle. When a user selects it, Vault runs one step: change
the record's state, start a workflow, run a Web Action, run an object action, or download a
formatted output. The action and its optional condition are XML in the component's `rule`
attribute. The condition says when the button shows and the `<action>` says what it does.

Start from the nearest working user action in the workspace or the retrieved lifecycle (SKILL.md
Step 2) and adapt it. Write one from the rules below only when there is nothing to copy. For a
document lifecycle read `doclifecycle-user-action.md` instead: the shapes differ, and
`lifecycle-rule-xml-conventions.md` compares them.

## Statement shape

```text
ALTER Objectlifecycle <lifecycle_name> (
   ADD Objectlifecyclestateuseraction <state_name>.<user_action_name>(
      label('<label>'),
      rule({
         <?xml version="1.0" encoding="UTF-8"?>
         <rule>...</rule>
      }),
      order(<n>),
      keyboard_shortcut('<shortcut>', '<shortcut>')
   )
);
```

| Attribute | Rule |
|---|---|
| `label` | required. The name users see. 60 characters at most |
| `rule` | required. 32,000 characters at most, counted between the braces of `rule({ ... })`, the XML declaration included |
| `order` | required. 0 or greater. The order the action displays in, and the thing that groups actions into rules (below) |
| `keyboard_shortcut` | optional, multi-value, two values at most. Each shortcut is a comma-separated list of key codes with at least one key that is not a modifier, for example `Meta,Ctrl,KeyA`. More than two values, or a shortcut made only of modifiers, fails with `GEN-FADDS-II-1035` |

- A literal `}` inside the XML is written `\}`.
- `MODIFY Objectlifecyclestateuseraction <state_name>.<user_action_name> ( ... )` changes `rule`,
  `label` or `keyboard_shortcut`. `DROP Objectlifecyclestateuseraction <state_name>.<user_action_name>`
  removes it.

In a workspace the user action is declared inside the lifecycle's own `.mdl`, and its rule XML is a
flat file in the same folder:

```text
components/Objectlifecycle/<lifecycle_name>/
  <lifecycle_name>.mdl
  Objectlifecyclestateuseraction.<state_name>.<user_action_name>.rule.xml
```

```text
   Objectlifecyclestateuseraction draft_state__c.submit_for_approval__c(
      label('Submit for Approval'),
      rule(@Objectlifecyclestateuseraction.draft_state__c.submit_for_approval__c.rule.xml),
      order(1000)
   ),
```

There is no folder or `.mdl` per user action. A folder named `<state_name>.<user_action_name>/`
with its own `.mdl` and `rule.xml` is not read: `vault config push --dry-run` reports no change and
no error, and nothing deploys.

## The `rule` document

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rule>
  <expression ... />
  <actions>
    <action type="..." />
  </actions>
</rule>
```

- `<rule>` holds exactly one `<actions>` and at most one `<expression>` before it.
- `<actions>` holds exactly one `<action>`. Vault accepts a second at deploy, but it is not
  supported, so never write one. A user action that starts a workflow does only that (SKILL.md
  Step 6).
- The `<expression>` is the condition for showing the action. A rule without one always shows it.

## Action types

Take the `type` from this table, chosen by what the button does. The values are case-sensitive.

| The button | `<action type="...">` | Carries |
|---|---|---|
| Changes the record's state | `LIFECYCLE_STATE_CHANGE_ACTION` | `transitionState="Objectlifecyclestate.<state_name>"` |
| Starts an object workflow | `LIFECYCLE_RUN_WORKFLOW_ACTION` | `objectWorkflow="Objectworkflow.<workflow_name>"`, and the two menu attributes below |
| Runs a Web Action | `LIFECYCLE_CUSTOM_ACTION_ACTION` | `customAction="Link.<link_name>"` |
| Downloads a formatted output | `platform.all.formattedOutputs` | child `<templateKey>`, the formatted output template's name |
| Runs an object action | `Objectaction.<object_name>.<object_action_name>` | child `<lcActionLabelXmlIdentifier>`, the label |

The component references keep their prefix: `Objectlifecyclestate.`, `Objectworkflow.`, `Link.`.

### Change State

```xml
<action type="LIFECYCLE_STATE_CHANGE_ACTION" transitionState="Objectlifecyclestate.draft_state__c" />
```

`transitionState` names an existing, active state of the same lifecycle. The state the action
belongs to is allowed as the target. A state that is the target of a Change State action stays
active.

### Run Workflow

```xml
<action type="LIFECYCLE_RUN_WORKFLOW_ACTION" objectWorkflow="Objectworkflow.job_test__c" displayInAllActionsMenu="true" actionIcon="sync__sys" />
```

| Attribute | Rule |
|---|---|
| `objectWorkflow` | required. A workflow in the same lifecycle as the user action (`OLC-FADDS-II-12773` otherwise), and active. Check that before deploying, or say it is unchecked |
| `displayInAllActionsMenu` | optional, `true` or `false`. Whether the action also shows in the All Actions menu |
| `actionIcon` | required when `displayInAllActionsMenu` is `true` (`GEN-FADDS-II-1006` otherwise) and left out when it is not (`GEN-FADDS-II-1060`). Ask for one or choose one, and say which |

Valid `actionIcon` values: `create__sys`, `update__sys`, `delete__sys`, `save__sys`, `remove__sys`,
`send__sys`, `import__sys`, `export__sys`, `generate__sys`, `sync__sys`.

Once `displayInAllActionsMenu` is `true` it stays `true`. A `MODIFY` that changes it is rejected
with `GEN-FALT-II-1061`. `MODIFY` can still change `actionIcon`, `label` and `keyboard_shortcut`.
Tell the user before setting it.

`displayInAllActionsMenu` and `actionIcon` belong to Run Workflow only. Leave them off every other
type. Vault does not flag them there, so a stray attribute is not reported.

### Web Action

A Web Action is a `Link` component, and it has to exist first:

```text
CREATE Link company_portal__c (
   label('Company Portal'),
   url('https://example.com'),
   component('Object'),
   target('blank')
);
```

```xml
<action type="LIFECYCLE_CUSTOM_ACTION_ACTION" customAction="Link.company_portal__c" />
```

### Formatted output

```xml
<action type="platform.all.formattedOutputs">
  <templateKey>case_summary_template__c</templateKey>
</action>
```

### Object action

Runs an object action defined on the lifecycle's object, such as one backed by a Vault Java SDK
record action.

```xml
<action type="Objectaction.workflow_job_object__c.workflowjobrecordaction__c">
  <lcActionLabelXmlIdentifier>My label</lcActionLabelXmlIdentifier>
</action>
```

- `<object_name>` in the `type` is the lifecycle's object (`OLC-FADDS-II-12759` otherwise).
- `<lcActionLabelXmlIdentifier>` is required and holds the label.
- The object action has Available in All Lifecycle States cleared. With that option selected the
  action is already available in every state and cannot also be added to a state.
- Parameters go in `<configParameters>` and must be declared by the record action.

## The rule condition

The optional `<expression>` directly under `<rule>` limits when the action is available. It is a
tree of comparison nodes over fields of the lifecycle's own object:

```xml
<rule>
  <expression operator="isNotBlank">
    <expression operator="field" type="string"><value>Object.equipment_request__c.justification__c</value></expression>
  </expression>
  <actions>
    <action type="LIFECYCLE_STATE_CHANGE_ACTION" transitionState="Objectlifecyclestate.draft_state__c" />
  </actions>
</rule>
```

The grammar is the one object entry actions use, and `objectlifecycle-entry-action.md` has the
full tables. In short:

- `type` goes only on the `field` and `value` leaves, lowercase. A `field` is
  `Object.<object_name>.<field_name>`.
- Text, Long Text, Picklist and Object reference fields are `string`; Number is `number`; Date is
  `date`; DateTime is `datetime`; Yes/No is `boolean`.
- Operators by field type. Text: `eq`, `ne`, `startsWith`, `isBlank`, `isNotBlank`. Picklist and
  Object reference: `in`, `eq`, `ne`, `isBlank`, `isNotBlank`. Number: `eq`, `ne`, `gt`, `lt`,
  `isBlank`, `isNotBlank`. Yes/No: `eq`, `isBlank`, `isNotBlank` (no `ne`; test false with `eq` and
  `false`). Date and DateTime: the relative-date operators, `isBlank`, `isNotBlank`. Long Text:
  `isBlank`, `isNotBlank`. Vault enforces this with `OLC-FADDS-II-12517`.
- A picklist value is its value name (`laptop__c`), not its label.
- `and` takes two or more comparison nodes and never nests. `or` is not available.
- `qualifier="veeva.ecm.common.care.condition.metadata.field"` is optional on a comparison node
  whose operand is a field. When the new action shares a thousand-block with a retrieved one, copy
  that condition with its `qualifier` as it came, or the deploy fails with `OLC-FALT-II-12009`.

A formula condition sets `formulaConditionType="true"` on `<rule>`, and `<expression>` then holds
formula text that returns a Yes/No value and names fields by bare API name:

```xml
<rule formulaConditionType="true">
  <expression>NOT(ISBLANK(name__v))</expression>
  <actions>
    <action type="LIFECYCLE_STATE_CHANGE_ACTION" transitionState="Objectlifecyclestate.draft_state__c" />
  </actions>
</rule>
```

Function names are case-sensitive, field names are API names, and `>` is written `&gt;` inside the
XML. A formula Vault cannot parse is rejected with `GEN-FADDS-II-1035` and fails the whole
lifecycle statement.

## Choosing `order`: the thousand-block rule

On one state, `order` groups user actions into rules. Actions whose `order` values fall in the same
thousand-block (1000 to 1999, 2000 to 2999, and so on) belong to one rule and must have compatible
conditions. Actions in different blocks are independent. So look at the user actions already on the
state before choosing `order`.

| Already in the block | Added to the same block | Allowed |
|---|---|---|
| No condition | another action with no condition | yes |
| Expression condition | the same condition (same operator tree, same `qualifier`), any target and name | yes |
| Expression condition | a different expression condition | no |
| Expression condition | no condition | no |
| Expression condition | a formula condition, in either order | no |
| Formula condition | another formula condition, same or different | yes |

A rejected combination fails with `OLC-FALT-II-12009` ("Cannot create multiple rules in the same
block with different conditions") from `ALTER`, and `OLC-FREC-II-12009` from `RECREATE`, which is
what a workspace push sends. With `ALTER` the first action stays deployed. With `RECREATE` the
whole lifecycle fails and none of it deploys. Give actions with different conditions orders in
different thousand-blocks. 2999 and 3000 are different blocks; 3000 and 3999 are the same one.

## Complete example

A Reopen button on a cancelled request, shown only when `justification__c` has a value, with two
keyboard shortcuts:

```text
ALTER Objectlifecycle equipment_request_lifecycle__c (
   ADD Objectlifecyclestateuseraction cancelled_state__c.reopen_useraction__c(
      label('Reopen'),
      rule({
         <?xml version="1.0" encoding="UTF-8"?>
         <rule>
           <expression operator="isNotBlank">
             <expression operator="field" type="string"><value>Object.equipment_request__c.justification__c</value></expression>
           </expression>
           <actions>
             <action type="LIFECYCLE_STATE_CHANGE_ACTION" transitionState="Objectlifecyclestate.draft_state__c" />
           </actions>
         </rule>
      }),
      order(1000),
      keyboard_shortcut('Meta,Ctrl,KeyA', 'Meta,Ctrl,KeyB')
   )
);
```

## Errors that name the cause

| Vault returns | Cause |
|---|---|
| `OLC-FADDS-II-1023` | a `transitionState`, `customAction` or picklist value that does not exist |
| `GEN-FADDS-II-1023` | an `actionIcon` that is not in the list |
| `GEN-FADDS-II-1006` | `displayInAllActionsMenu="true"` without `actionIcon` |
| `GEN-FADDS-II-1060` | `actionIcon` while the menu flag is false or absent |
| `GEN-FALT-II-1061` | a `MODIFY` that changes `displayInAllActionsMenu` |
| `OLC-FADDS-II-12773` | a workflow that belongs to another lifecycle |
| `OLC-FADDS-II-12759` | an object action that is not on the lifecycle's object |
| `OLC-FADDS-II-12598` | an action `type` Vault does not know |
| `GEN-FADDS-II-1035` | a `keyboard_shortcut` with more than two values or no non-modifier key, or a formula Vault cannot parse |
| `GEN-FADDS-PR-1006` | `label` or `order` missing, or a formula condition with an empty formula |
| `OLC-FALT-II-12009`, `OLC-FREC-II-12009` | conflicting conditions in one `order` thousand-block |

Not reported as errors, so check them yourself: menu attributes on a type other than Run Workflow,
and more than one `<action>` in a rule.

## After it runs

Retrieve the lifecycle again and find the user action. A `SUCCESS` with it missing or unchanged is
the silent no-op in SKILL.md Step 7. Then have the user open a record in that state and confirm the
button shows when the condition holds and does what was asked.

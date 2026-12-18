# Document Lifecycle User Actions: the `user_action` XML

Read this before writing or changing the buttons that show on documents in a document lifecycle
state. When a user selects one, Vault runs one step: change the document's state, start a document
workflow, run a Web Action, or run an application action such as Generate Signature Page. On a
document lifecycle the user actions are not components. All of them for a state, and the
conditions for showing them, are one XML value in the `user_action` attribute of
`Doclifecyclestate`. Do not use `Objectlifecyclestateuseraction`, and do not
`ADD Doclifecyclestateuseraction`: there is no such component, Vault only warns
(`GEN-WADDS-II-1002`, "Unknown sub-component ... ignored"), and nothing deploys.
`lifecycle-rule-xml-conventions.md` compares the object and document families.

Because the attribute replaces the whole value, retrieve the state's existing user actions first
(SKILL.md Step 2) and resend them with the change. Say that to the user before a push.

## Statement shape

```text
ALTER Doclifecycle <lifecycle_name> (
   MODIFY Doclifecyclestate <state_name> (
      user_action({<?xml version="1.0" encoding="UTF-8"?>
<rules>
  ...
</rules>})
   )
);
```

- `user_action` replaces the whole value. To add or change one action, send every action for the
  state. `user_action()` or `<rules/>` means no user actions.
- The value is 128,000 characters at most, counted between the braces.
- A literal `}` inside the XML is written `\}`.
- A new state takes `label`, `active`, `order` and an inline `user_action` in one
  `ADD Doclifecyclestate`. `active` is required.

### In a workspace

The XML is a flat file beside the lifecycle's `.mdl`, holding the XML declaration and then
`<rules>`:

```text
components/Doclifecycle/<lifecycle_name>/
  <lifecycle_name>.mdl
  Doclifecyclestate.<state_name>.user_action.xml
```

and the state's block in the `.mdl` points at it with
`user_action(@Doclifecyclestate.<state_name>.user_action.xml)`.

A push deploys the lifecycle with `RECREATE`, which resets any attribute the state block does not
state. A real state block holds `label`, `active`, `order`, `description`, `cancel_state`,
`skip_cancel_state`, `skip_entry_actions_cancel_state`, `entry_criteria`, `entry_action`,
`user_action` and `security_settings`. Copy the state's existing block from the pulled `.mdl` and
edit only the `user_action(...)` line and its sidecar file. Do not write a state block from memory:
a `description` left out is reset to empty. There is no folder or `.mdl` per state, and a folder
`Doclifecyclestate/<state_name>/` is not read: `vault config push --dry-run` reports no change and
no error.

## The XML document

```xml
<rules>
  <rule>
    <expression ... />
    <actions>
      <action type="CHECK_USER_ACTION">
        <UserAction actionType="..." ... />
      </action>
      <action type="documentLifecycleUserAction.all.generateSignaturePage" public_key="..." action_label="..." />
    </actions>
  </rule>
</rules>
```

- The root is `<rules>`. Each `<rule>` holds one `<actions>` with at least one `<action>`, and at
  most one `<expression>` before it, the condition for showing the rule's actions. A rule without
  one has no condition.
- A rule may hold several `<action>` elements. Rules and actions display in the order written.
- Two kinds of `<action>`: `type="CHECK_USER_ACTION"` with one `<UserAction>` child, for Change
  State, Run Workflow and Web Action; and an Application Action, which is a dotted `type` with no
  `<UserAction>` child.

## Change State, Run Workflow, Web Action

Each is `<action type="CHECK_USER_ACTION">` holding one `<UserAction>`. `actionType` selects the
behavior and is case-sensitive: `StateChange`, `RunWorkflow` or `Custom`. A lower-case value
returns `GEN-EALT-UE-801` with no reason.

| Attribute of `<UserAction>` | `StateChange` | `RunWorkflow` | `Custom` |
|---|---|---|---|
| `newState` | required | not used | not used |
| `workflowKey` | not used | required | not used |
| `flowType` | not used | required, `object` | not used |
| `displayInAllActionsMenu`, `actionIcon` | not used | optional | not used |
| `customActionKey` | not used | not used | required |
| `label` | optional | optional | replaced by the Link's label |
| `publicKey` | optional | optional | optional |

`publicKey` identifies the action within the state. When it is left out, Vault generates one from
the label (`Approve Now` becomes `approve_now__c`). Vault accepts duplicates, so give each action
in a state its own key.

### Change State

```xml
<action type="CHECK_USER_ACTION">
  <UserAction actionType="StateChange" newState="approved__c" label="Approve" publicKey="approve__c" />
</action>
```

`newState` is the bare state name, with no `Objectlifecyclestate.` prefix. It names an existing,
active state of this lifecycle that is not the Planned state (`planned__v`); `GEN-FMODS-II-1128`
otherwise. The state that holds the action is allowed as the target. When a user selects the
action, Vault enforces the target state's entry criteria and entry actions.

### Run Workflow

```xml
<action type="CHECK_USER_ACTION">
  <UserAction actionType="RunWorkflow" workflowKey="doc_approval__c" flowType="object" label="Send for Review" publicKey="send_for_review__c" />
</action>
```

| Attribute | Rule |
|---|---|
| `workflowKey` | required. The bare name of the `Objectworkflow`, with no prefix. It must exist, be a multi-document workflow for documents, be active, and belong to this document lifecycle. Check that before deploying, or say it is unchecked |
| `flowType` | required. `object`, the only value |
| `displayInAllActionsMenu` | optional, `true` or `false`. Whether the action also shows in the All Actions menu. Write it only when the user asks for that menu |
| `actionIcon` | required when `displayInAllActionsMenu` is `true` (`GEN-FMODS-II-1006` otherwise) and left out when it is not (`GEN-FMODS-II-1060`) |

Valid `actionIcon` values: `create__sys`, `update__sys`, `delete__sys`, `save__sys`, `remove__sys`,
`send__sys`, `import__sys`, `export__sys`, `generate__sys`, `sync__sys`.

Once `displayInAllActionsMenu` is `true` it must stay `true`. Vault accepts a `user_action`
replacement that sets it back to `false`, so it is on the skill to keep it `true` when resending
the state's actions. `displayInAllActionsMenu` and `actionIcon` belong to Run Workflow only; Vault
does not flag them on `StateChange` or `Custom`.

Keep to one user action per workflow in a state. Vault accepts two at deploy, and only one is
allowed.

### Web Action

```xml
<action type="CHECK_USER_ACTION">
  <UserAction actionType="Custom" customActionKey="company_portal__c" publicKey="open_portal__c" />
</action>
```

`customActionKey` is the bare name of an existing `Link` component, with no `Link.` prefix.

## Application Actions

A document user action that is not Change State, Run Workflow or Web Action is an Application
Action. It sets `<action type>` to its own dotted key and keeps its data on the `<action>` element
itself, as attributes or as child elements. There is no `<UserAction>` child and no
`CHECK_USER_ACTION` wrapper; a `<UserAction>` written there is accepted and dropped.

Take the key from this table and write it exactly. It is case-sensitive, and a wrong or unknown
key is rejected with `OLC-FMODS-II-12598`, which does not name the element.

| Action | `<action type="...">` | Data |
|---|---|---|
| Generate Signature Page | `documentLifecycleUserAction.all.generateSignaturePage` | attributes `public_key`, `action_label` |
| Create Related Record | `platform.all.createRelatedRecord` | child elements `actionLabel`, `object`, `objectType`, `objectFields`, `publicKey` |
| Generate Form | `documentLifecycleUserAction.base.formGeneration` | child elements `formGenType`, `actionLabel`, `publicKey`, `xmlElementRootIds` |
| Obsolete Dropped Slides | `documentLifecycleUserAction.promoMats.medComms.obsoleteDroppedSlides` | attributes `public_key`, `action_label_key` |
| Obsolete Related Presentation and Slides | `documentLifecycleUserAction.promoMats.medComms.obsoleteRelatedPresentationAnd` | attributes `public_key`, `action_label_key` |

The key and label names differ per action (`public_key` and `publicKey`, `action_label`,
`action_label_key` and `actionLabel`). Use the names in each action's own row and do not carry a
name from one action to another. Never write a `private_key` or `privateKey`: Vault drops it or
replaces it. Give each action its own key; Vault accepts duplicates.

A custom action created with the Vault Java SDK is not covered here.

### Generate Signature Page

```xml
<action type="documentLifecycleUserAction.all.generateSignaturePage" public_key="gen_sig_page__c" action_label="Generate Signature Page" />
```

`public_key` and `action_label` are optional attributes on `<action>`. When they are left out Vault
generates a key and uses the label `Generate Signature Page`. At run time the action is refused
when the document has no manifest signatures.

### Create Related Record

Creates a record of an object that references the document.

```xml
<action type="platform.all.createRelatedRecord">
  <actionLabel>Create Legal Hold Item</actionLabel>
  <object>legalhold_item__v</object>
  <objectType />
  <objectFields>document__v</objectFields>
  <publicKey>create_legal_hold_item__c</publicKey>
</action>
```

| Child element | Rule |
|---|---|
| `actionLabel` | required. The label users see |
| `object` | required. An object that exists (`GEN-EALT-UE-801` otherwise) |
| `objectType` | the element is always written. Empty, `<objectType />`, for the default object type. Leaving the element out is rejected with `OLC-FMODS-II-12598`. A value names an existing object type of the object |
| `objectFields` | required. The field on the object that references the document. Vault checks only that the field exists (`GEN-FMODS-II-1022` when it does not), so a wrong field that exists, such as `name__v`, deploys. Find the document reference field in the object's fields, or ask. Do not guess |
| `publicKey` | required |

Leaving out `actionLabel`, `object`, `objectFields` or `publicKey` is rejected with
`OLC-FMODS-II-12598`, which does not name the missing element.

### Generate Form

Generates filled forms for the document from XML Element records.

```xml
<action type="documentLifecycleUserAction.base.formGeneration">
  <formGenType>fda_form_generation_type</formGenType>
  <actionLabel>Generate Form FDA 2253</actionLabel>
  <xmlElementRootIds>
    <xmlElementRootId>0XE000000000101</xmlElementRootId>
  </xmlElementRootIds>
</action>
```

| Child element | Rule |
|---|---|
| `formGenType` | required. The key of the form generation type. Vault does not check it at deploy |
| `actionLabel` | required |
| `publicKey` | optional. Vault generates one when it is left out |
| `xmlElementRootIds` | required. One or more `<xmlElementRootId>`, each the ID of an XML Element record |

XML Element record IDs differ in every Vault, and Vault does not check them at deploy. Never invent
them: retrieve them from the target Vault or ask the user. Keep to five, the Admin UI limit, which
a deploy does not enforce. Leaving out `formGenType`, `actionLabel` or `xmlElementRootIds` returns
`GEN-EALT-UE-801`. The action is available only when the XML Element object exists, which means
form mapping has been turned on at least once.

### Obsolete Dropped Slides

```xml
<action type="documentLifecycleUserAction.promoMats.medComms.obsoleteDroppedSlides" public_key="obsolete_dropped_slides__c" action_label_key="Obsolete Dropped Slides" />
```

Runs on a binder made by Create Presentation and sets the slides that were removed from the
presentation to their obsolete state.

### Obsolete Related Presentation and Slides

```xml
<action type="documentLifecycleUserAction.promoMats.medComms.obsoleteRelatedPresentationAnd" public_key="obsolete_related_presentation__c" action_label_key="Obsolete Related Presentation and Slides" />
```

Runs on a related original document and sets the associated presentation and slides to their
obsolete state. The `type` ends in `...obsoleteRelatedPresentationAnd`. It does not spell out
`Slides`, and `...obsoleteRelatedPresentationAndSlides` is rejected with `OLC-FMODS-II-12598`.

For both slide actions, `public_key` and `action_label_key` are required attributes on `<action>`.
`action_label_key` ends in `_key` but holds the label text itself. `action_label` or `label` in its
place returns `GEN-EALT-UE-801` with no reason.

## Keyboard shortcuts

```xml
<action type="CHECK_USER_ACTION" keyboard_shortcut="Meta,Ctrl,KeyA|Ctrl,Shift,KeyB">
  <UserAction actionType="StateChange" newState="approved__c" label="Approve" publicKey="approve__c" />
</action>
```

- `keyboard_shortcut` is an attribute of `<action>`, on either kind of action.
- Shortcuts are separated with `|`, keys within one with `,`. Two shortcuts at most.
- Keys are keyboard event codes such as `KeyA` and `Digit1`, case-sensitive. The modifiers are
  `Ctrl`, `Meta`, `Shift` and `Alt`.
- Each shortcut needs at least one key that is not a modifier. `Alt,KeyA` is valid; `Ctrl,Shift`
  is not.
- A value that breaks these rules, or an empty one, fails with `GEN-FMODS-II-1035`.

## The rule condition

The optional `<expression>` directly under `<rule>` controls when the rule's actions show.

```xml
<rules>
  <rule>
    <expression operator="gt">
      <expression operator="field" type="number"><value>Document.size__v</value></expression>
      <expression operator="value" type="number"><value>0</value></expression>
    </expression>
    <actions>
      <action type="CHECK_USER_ACTION">
        <UserAction actionType="StateChange" newState="approved__c" label="Approve" publicKey="approve__c" />
      </action>
    </actions>
  </rule>
  <rule>
    <actions>
      <action type="CHECK_USER_ACTION">
        <UserAction actionType="RunWorkflow" workflowKey="doc_approval__c" flowType="object" label="Send for Review" publicKey="send_for_review__c" />
      </action>
    </actions>
  </rule>
</rules>
```

- A `field` is `Document.<field_name>` and must exist. Use the API name, not the label: the field
  labelled Last Modified Date is `version_modified_date__v`, and `Document.modified_date__v` fails
  the whole lifecycle deploy (`DLC-FADDS-II-12509` from a push, `DLC-FMODS-II-12509` from `ALTER`).
  Look names up in the document properties metadata (`GET /metadata/objects/documents/properties`).
- `type` is required on `field` and `value`, lowercase, matching the field's data type
  (`OLC-FMODS-II-12510` on a mismatch, `OLC-FMODS-II-12523` when it is upper case or missing). It
  is never written on the operator node. Picklist and reference fields are `string`.
- A picklist or reference value is its name, not its label. `Document.status__v` works here, with
  the state name as the value.
- Leave `qualifier` out. Write one `<expression>` per rule; Vault does not reject a second.

| Operators | Children | Field type |
|---|---|---|
| `eq`, `ne` | one `field`, one `value` | any |
| `gt`, `gte`, `lt`, `lte` | one `field`, one `value` | number only |
| `startsWith` | one `field`, one `value` | text |
| `in`, `notIn` | one `field`, then one `value` per listed value | any |
| `isBlank`, `isNotBlank` | one `field` | any |
| `and` | two or more of the rows above. Never another `and`, never a bare `field` or `value` | |

Vault enforces the field type for these operators (`OLC-FMODS-II-12503`). `or` and `between` are
rejected with `OLC-FMODS-II-1044`.

With `formulaConditionType="true"` on `<rule>`, `<expression>` holds formula text, for example
`<expression>Document.size__v &gt; 0</expression>`. Fields keep the `Document.` prefix
(`GEN-FMODS-II-1035` without it) and the formula returns a Yes/No value.

## Errors that name the cause

| Vault returns | Cause |
|---|---|
| `GEN-WADDS-II-1002`, status `WARNING`, nothing deployed | `ADD Doclifecyclestateuseraction`: no such component |
| `GEN-FMODS-II-1128` | a `newState` that is `planned__v` or not a state of the lifecycle |
| `GEN-FMODS-II-1023` | an `actionIcon` not in the list; a `workflowKey` that is not a multi-document workflow of this lifecycle; a `customActionKey` that names no Link; a picklist or document type value that does not exist |
| `GEN-FMODS-II-1006`, `GEN-FMODS-II-1060` | `displayInAllActionsMenu="true"` without `actionIcon`; `actionIcon` without the flag |
| `GEN-FMODS-II-1035` | a bad `keyboard_shortcut`; a formula field without the `Document.` prefix |
| `DLC-FMODS-II-12509` | a condition on a field that does not exist |
| `OLC-FMODS-II-12511` | a rule with no `<action>` |
| `OLC-FMODS-II-12598` | an Application Action key Vault does not know, or a Create Related Record with an element missing. The message does not name the element |
| `GEN-FMODS-II-1022` | a Create Related Record `objectFields` field that does not exist |
| `GEN-EALT-UE-801`, status `EXCEPTION`, no reason | a lower-case `actionType`; a Create Related Record `object` or `objectType` that does not exist; a Generate Form or slide action with a required item missing or misnamed |

`OLC-FMODS-II-12598` and `GEN-EALT-UE-801` do not name the offending element, so check each
Application Action against its own row. A rejected statement leaves the state's previous value in
place.

## After it runs

Retrieve the lifecycle again and read the state's `user_action`. Vault reorders attributes, moves
`keyboard_shortcut` onto `<UserAction>`, adds generated keys, replaces a Web Action's `label` with
the Link's, re-cases formula function names and drops comments and indentation. That is not a
failure. Then have the user open a document in that state and confirm each button shows when its
condition holds and does what was asked.

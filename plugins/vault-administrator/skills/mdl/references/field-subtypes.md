# Field subtypes in MDL

Email, Link, Phone, Currency, Percent and Time are field types in the Admin UI. In MDL each one is
a base `type` of `String` (Text) or `Number` plus a `subtype`. Sending the UI name as the `type`
fails: `type('Time')` returns `Enum list does not contain values: [Time]`.

## The six subtypes

| UI field type | `type` | `subtype` | Set by Vault | Format mask, set by Vault | Value format |
|---|---|---|---|---|---|
| Time | `String` | `Time` | `max_length(8)` | `TimeFormat()` | `HH:MM:SS`, 24-hour; the API rejects a value in any other format |
| Email | `String` | `Email` | `max_length(128)` | `EmailFormat()` | Text; Vault does not check that it is a valid address |
| Phone | `String` | `Phone` | `max_length(40)` | `PhoneFormat()` | Free text, formatted for display where possible |
| Link | `String` | `Link` | `max_length(255)` | `LinkFormat("new_window")` | The full URL; not validated |
| Percent | `Number` | `Percent` | `min_value(-1)`, `max_value(1)`, `scale(3)` | `PercentFormat()` | A decimal: 15.5% is `0.155` |
| Currency | `Number` | `Currency` | `min_value(-1000000000000000)`, `max_value(1000000000000000)`, `scale(6)` | none | A plain number |

Write the `type` and the `subtype` and leave the rest of the table to Vault:

- Leave `max_length` out of a Time, Email, Phone or Link field. Vault sets it and it cannot be
  changed, even when the user asks for a different length. A `RECREATE` that states it uses the
  value in the table.
- Leave `min_value`, `max_value` and `scale` out of a Percent or Currency field. Vault fills them
  in and they appear on the next retrieve. State them only when the user asks for specific limits
  (a 0 to 100% rate is a minimum of 0 and a maximum of 1).
- The other attributes are the ones any Text or Number field takes, `list_column` included.

```text
ALTER Object product_complaint__c (
   ADD Field complaint_time__c (
      label('Complaint Time'),
      type('String'),
      subtype('Time'),
      active(true),
      required(false),
      list_column(false)
   )
);
```

## Format masks

Email, Link, Phone, Percent and Time fields carry their own format mask. Vault fills it in and it
cannot be changed, apart from the Link target. Leave `format_mask` out of the MDL. A `RECREATE`
that states it uses the mask in the table.

A Link field opens in a new window. Only when the user asks for the link to open in the same
window, state the mask:

```text
format_mask('LinkFormat("same_window")')
```

These five can still take a control binding.

## Currency generates two fields

Vault creates a corporate currency field for each Currency field, named for it with `_corp__sys`
(`cost__c` gets `cost_corp__sys`), and adds `local_currency__sys` to an object when it gets its
first Currency field. Do not add either one in MDL. Tell the user that both appear on the next
retrieve. The corporate field is not editable. Neither is a stray, so do not plan their removal.
A Currency field can go in the same statement as other fields.

## Taking the shape and checking it

- Take a new subtype field from this file or from a retrieved field of the same subtype, and tell
  the user which one you used.
- The set of `type` values on an object cannot show a subtype: a Time field appears as `String`.
  Read `subtype` on each field.
- When you read back a new field, report both `type` and `subtype`.

# Read role entitlements for ADM

Use this One Identity Manager endpoint to retrieve eligible role–entitlement assignments for a configuration item (CI). **Each row represents one assignment.** A role with three eligible entitlements appears in three rows. Roles without eligible entitlements are omitted.

One Identity Manager applies eligibility rules and removes linked ADS/UNS duplicates within each role and application before pagination. Preserve all returned assignments, including those that share a role ID.

## Request

Use the existing orchestration login for the target environment. The account needs read access to the generic API method, the view and the requested columns. In Bruno, run the environment’s login request and enter the query parameters in **Params**.

```http
GET {{apiServerBaseUrl}}/portal/generic/CCC_ADMRoleEntitlements
```

The base URL includes `/ApiServer`. Replace the example CI `CI7693013` with the target CI in every request.

| Query parameter | Example value |
| --- | --- |
| `filter` | `[{"ColumnName":"App_CCC_CMDBID","CompareOp":0,"Value1":"CI7693013"}]` |
| `withProperties` | `UID_ESetHasEntitlement,Asgn_UID_ESet,Asgn_Entitlement,App_CCC_CMDBID` |
| `OrderBy` | `UID_ESetHasEntitlement` |
| `StartIndex` | `0` |
| `PageSize` | `100` |

### Limit the request to one role

Keep the CI condition and add the role UID to the same `filter` array. Replace `<role UID>` with the role’s One Identity Manager identifier.

```json
[
  {"ColumnName":"App_CCC_CMDBID","CompareOp":0,"Value1":"CI7693013"},
  {"ColumnName":"Asgn_UID_ESet","CompareOp":0,"Value1":"<role UID>"}
]
```

### Retrieve all pages

Start at `StartIndex=0`. After each successful request, process the rows in `Entities`. If the page contains fewer than 100 rows, stop. Otherwise, increase `StartIndex` by the number of rows received and repeat with the same filter, properties and sort order.

For example, 230 assignments require requests at offsets `0`, `100` and `200`. If the final page is full, the next request returns an empty page. No separate count request is needed.

## Map assignments to ADM

For each item in `Entities`, read `Columns.<field>.Value` and create one ADM record.

| One Identity Manager field | ADM field | Usage |
| --- | --- | --- |
| `UID_ESetHasEntitlement` | `UIDRoleEntitlement` | Unique ID of the assignment. Use this to distinguish assignments for the same role. |
| `Asgn_UID_ESet` | `UIDRole` | Role ID. Multiple assignments can share this value. |
| `Asgn_Entitlement` | `ObjectKeyEntitlement` | Copy the complete object key, including all XML tags. |

The example requests `App_CCC_CMDBID` to identify the CI in the API response. Omit it from the ADM record.

### Example mapping

The following example uses illustrative values and shows only the relevant response fields.

```json
{
  "Entities": [
    {
      "Columns": {
        "UID_ESetHasEntitlement": {"Value": "assignment-01"},
        "Asgn_UID_ESet": {"Value": "role-01"},
        "Asgn_Entitlement": {"Value": "<Key><T>ADSGroup</T><P>group-01</P></Key>"},
        "App_CCC_CMDBID": {"Value": "CI7693013"}
      }
    }
  ]
}
```

The corresponding ADM record is

```json
{
  "UIDRoleEntitlement": "assignment-01",
  "UIDRole": "role-01",
  "ObjectKeyEntitlement": "<Key><T>ADSGroup</T><P>group-01</P></Key>"
}
```

## Optional response fields

Append any additional fields you need to the comma-separated `withProperties` value.

| Category | Fields |
| --- | --- |
| Role | `ESet_Ident_ESet`, `ESet_DisplayName`, `ESet_Description`, `ESet_UID_PersonResponsible`, `ESet_IsForITShop`, `ESet_CCC_StatusIndicator` |
| Application | `App_UID_Application`, `App_CCC_IsMainApplication` |
| Entitlement | `Ent_TableName`, `Ent_DisplayName`, `Ent_Description`, `Ent_CCC_StatusIndicator` |
| ADS only | `ADS_CCC_ObjectKeyLinkedTo` |
| LDAP only | `LDAP_StructuralObjectClass` |

# Office 365 Parser — AppId Enrichment for MailItemsAccessed Events

**Parser file:** `Office365Parser-V2-1:9:46`
**Date:** July 28, 2026
**Status:** Ready for deployment / pending post-implementation verification

## Objective

Capture the application identifier used to access a mailbox for the two `MailItemsAccessed` event types, to support mailbox-access auditing and investigation.

## Event Types in Scope

| Event Type | Source Record Type |
|---|---|
| `MS_OFFICE365_Exchange_MailItemsAccessed` | `office365RecordType` 1/2/3 (Exchange single item) |
| `MS_OFFICE365_ExchangeItemAggregated_MailItemsAccessed` | `office365RecordType` 50 (Exchange item aggregated) |

This change is **intentionally scoped narrow** — it only applies to the two event types above. No other event types are affected.

## Attribute Used

| Attribute | Value Type | Notes |
|---|---|---|
| `applicationIdStr` | `STRING` | Existing schema attribute, display name "Application Id String". Already used elsewhere in this parser for the `ApplicationId` field. |

### Why `applicationIdStr` and not `clientAppId`

The raw log values for `ClientAppId`, `HostAppId`, and `AppId` are **GUIDs** (e.g. `9199bf20-a13f-4107-85dc-02114787ef48`), not integers.

The schema's existing `clientAppId` attribute is typed as `UINT32`, which cannot hold a GUID-formatted string. Attempting to use it caused a parser execution error:

```
Failed to execute node: setEventAttribute. Please check the usage of API and attribute name.
```

`applicationIdStr` is `STRING`-typed and already established in this parser as the convention for GUID-style application identifiers, so it was used instead. No new custom attribute was required.

## Raw Fields Collected

Added to the main `<collectAndSetAttrByJSON src="$_body">` block as temporary variables:

```xml
<attrKeyMap attr="_hostAppId" key="HostAppId"/>
<attrKeyMap attr="_clientAppId" key="ClientAppId"/>
<attrKeyMap attr="_appId" key="AppId"/>
```

## Logic Per Event Type

Placed **after** the main `office365RecordType` `<choose>` block resolves `$eventType` (required, since both event types are only finalized inside that block):

```xml
<choose>
    <when test="$eventType = 'MS_OFFICE365_Exchange_MailItemsAccessed'">
        <when test="exist _hostAppId">
            <setEventAttribute attr="applicationIdStr">$_hostAppId</setEventAttribute>
        </when>
    </when>
    <when test="$eventType = 'MS_OFFICE365_ExchangeItemAggregated_MailItemsAccessed'">
        <choose>
            <when test="exist _clientAppId">
                <setEventAttribute attr="applicationIdStr">$_clientAppId</setEventAttribute>
            </when>
            <when test="exist _appId">
                <setEventAttribute attr="applicationIdStr">$_appId</setEventAttribute>
            </when>
            <otherwise/>
        </choose>
    </when>
    <otherwise/>
</choose>
```

| Event Type | Field Priority |
|---|---|
| `MS_OFFICE365_Exchange_MailItemsAccessed` | `HostAppId` |
| `MS_OFFICE365_ExchangeItemAggregated_MailItemsAccessed` | `ClientAppId` → fallback `AppId` |

## Source IP

No change required. `ClientIPAddress` is already generically mapped to `srcIpAddr` for all event types in this parser, so Source IP populates automatically for both events above.

## Sample Log Validation

**Non-aggregated event** (`MS_OFFICE365_Exchange_MailItemsAccessed`):
```json
{"HostAppId":"38119795-1604-4235-b276-6155a2f1dfa0", "ClientIPAddress":"2401:4900:8fd9:bb66:3560:f635:e481:8961", ...}
```
→ `applicationIdStr = 38119795-1604-4235-b276-6155a2f1dfa0` (from `HostAppId`)

**Aggregated event** (`MS_OFFICE365_ExchangeItemAggregated_MailItemsAccessed`):
```json
{"AppId":"9199bf20-a13f-4107-85dc-02114787ef48", "ClientAppId":"9199bf20-a13f-4107-85dc-02114787ef48", "ClientIPAddress":"202.54.177.58", ...}
```
→ `applicationIdStr = 9199bf20-a13f-4107-85dc-02114787ef48` (from `ClientAppId`, checked first)

## Next Steps

- Pull and implement `Office365Parser-V2-1:9:46`.
- Post-deployment, verify `applicationIdStr` and `srcIpAddr` populate as expected against live traffic for both event types.

# R-3 Filter Discovery & Schema Freeze Summary

- generated_at: 2026-12-28T21:53:12
- schema_id: firewall-filter-projection-v1
- schema_manifest_sha256: `2f1e061417ba03c6aa34d085b46980dc5b43685ac0a8a3b2bd6b8b6b10f6a64a`

## Classes / actual types
| class | cmdlet | actual_type | props_total | policy_semantic_props |
|---|---|---|---|---|
| Application | Get-NetFirewallApplicationFilter | MSFT_NetApplicationFilter | 20 | AppPath, Package, IsNegated |
| Address | Get-NetFirewallAddressFilter | MSFT_NetAddressFilter | 20 | LocalAddress, RemoteAddress, IsNegated |
| Port | Get-NetFirewallPortFilter | MSFT_NetProtocolPortFilter | 23 | LocalPort, RemotePort, Protocol, IcmpType, DynamicTransport, IsNegated |
| Service | Get-NetFirewallServiceFilter | MSFT_NetServiceFilter | 19 | ServiceName, IsNegated |
| Interface | Get-NetFirewallInterfaceFilter | MSFT_NetInterfaceFilter | 19 | InterfaceAlias, IsNegated |
| InterfaceType | Get-NetFirewallInterfaceTypeFilter | MSFT_NetInterfaceTypeFilter | 19 | InterfaceType, IsNegated |
| Security | Get-NetFirewallSecurityFilter | MSFT_NetNetworkLayerSecurityFilter | 24 | Authentication, Encryption, OverrideBlockRules, LocalUsers, RemoteUsers, RemoteMachines, IsNegated |

## Candidate vs actual differences noted
- Application: candidate `Program` -> actual `AppPath`; `Package` present.
- Service: candidate `Service` -> actual `ServiceName`.
- Security: candidate `LocalUserOnly`/`RemoteUserOnly` not present; actual `LocalUsers`, `RemoteUsers`, `RemoteMachines`.
- Port: actual also has `IcmpType`, `DynamicTransport` (included as policy-semantic).
- `IsNegated` exists on all 7 classes; included as policy-semantic modifier.
- `Name` of rules: not always GUID (built-in rules use friendly IDs such as `NETDIS-UPnPHost-Out-TCP`); canonical_name_lower = invariant lowercase of Name (GUID normalized to lowercase no-brace form when it matches GUID syntax).

## Failures / boundaries
- {'class': 'Address', 'type': 'class_level_enumeration_query_failed', 'error': '拒绝访问。 ', 'cmdlet': 'Get-NetFirewallAddressFilter', 'note': 'non-admin direct enumeration without -AssociatedNetFirewallRule returned access denied; per-rule association queries succeeded in sample (see r3_discovery_objects.json)'}
- {'class': 'Port', 'type': 'class_level_enumeration_query_failed', 'error': '拒绝访问。 ', 'cmdlet': 'Get-NetFirewallPortFilter', 'note': 'non-admin direct enumeration without -AssociatedNetFirewallRule returned access denied; per-rule association queries succeeded in sample (see r3_discovery_objects.json)'}
- {'class': 'Interface', 'type': 'class_level_enumeration_query_failed', 'error': '拒绝访问。 ', 'cmdlet': 'Get-NetFirewallInterfaceFilter', 'note': 'non-admin direct enumeration without -AssociatedNetFirewallRule returned access denied; per-rule association queries succeeded in sample (see r3_discovery_objects.json)'}
- {'class': 'InterfaceType', 'type': 'class_level_enumeration_query_failed', 'error': '拒绝访问。 ', 'cmdlet': 'Get-NetFirewallInterfaceTypeFilter', 'note': 'non-admin direct enumeration without -AssociatedNetFirewallRule returned access denied; per-rule association queries succeeded in sample (see r3_discovery_objects.json)'}

## Result
- Schema frozen (firewall-filter-projection-v1); unclassified policy-relevant properties: none; schema_manifest_sha256 recorded.

# axiolive
Axio Monitoring Mobile App v1.1 — Complete Developer Specification (with Roles & Access)

Flutter · iOS & Android · BLE + MQTT/HTTP · ThingsBoard CE · Schema-Driven UI · Offline-first
Reference (no-code prototyping): https://appinventor.mit.edu/

0) Purpose & Scope

Developer-ready, end-to-end spec for Axio Monitoring v1.1. Includes roles & access control (RBAC/ABAC), feature set, architecture, BLE/GATT, OTA, data contracts, notifications, admin, offline sync, security, observability, testing, CI/CD, and store release.
Targets multi-domain use cases: Health Monitoring, Remote Patient, Cattle Monitoring, Smart Home.

1) Product Overview
1.1 Goals

One app, many devices (wristbands, infant socks, ECG/EEG, neurostim, livestock tags, sports trackers, home sensors).

Schema-driven UI: add device types without app update.

Real-time telemetry + alarms/notifications.

Admin for fleet/users/templates/OTA.

Offline-first with durable sync to ThingsBoard CE (TB).

One-click graphs for any key; CSV export.

1.2 User Categories (Org- & Device-Level Roles)
Organization (“Tenant”) Roles
Role	For	Core Capabilities
System Admin	SaaS operator	Manage tenants, global templates, firmware catalogs, analytics, escalations. (Usually web-only; hidden in mobile builds unless debug)
Tenant Admin	Customer org lead	Billing profile, org settings, user invites/roles, fleet view, policies, geofences, global alerts, firmware assignments.
Developer (OEM/App Team)	Internal devs	Template registry edits, staging tenants, debug tools, simulator devices, feature flags. (debug builds only)
Support Agent	Helpdesk/NOC	Read-only fleet + alarms, start temporary support sessions (masked PII), request consented screen-share/log bundle.
Data Analyst	BI/QA	Read-only telemetry/history (anonymized options), CSV exports, report builder. No device control.
Auditor	Compliance	Read-only everything incl. audit logs; export DSR reports; cannot change state.
Device-Level Roles (per device or group)
Role	Scope	Capabilities
Owner	Single device	Full control: pair/unpair, share, rename, set thresholds, run commands, DFU, delete.
Manager	Device/Group	Edit settings, run commands, view/export, ack alarms. No delete/unpair.
Viewer	Device/Group	View telemetry/history, export CSV, receive notifications (as configured).
Caregiver / Coach	Device/Group	Viewer + limited acks + notes/events. Cannot change thresholds/DFU.
Field Technician	Device/Group	Provision/claim, DFU, diagnostics, no PII telemetry view (masked). Time-boxed access.
Guest	Device	Temporary read-only via link or code with TTL; no history export by default.

Mapping to TB CE: Tenant ↔ TB Tenant; Tenant Admin ↔ Tenant Administrator; Users ↔ Customer Users; Device-level roles enforced via attributes/relations and app-side gating.

2) Access Control Model (RBAC + ABAC)
2.1 Concepts

Tenancy → Groups (folders/tags) → Devices.

Subjects: user with (tenantId, roles[], memberships[]).

Resources: device/group/org objects with attributes (ownerId, tenantId, tags, piiLevel, clinical).

2.2 Policy Evaluation

RBAC: role grants base permissions (e.g., tenant.admin.devices.assign).

ABAC: attribute conditions refine access (e.g., resource.tenantId==user.tenantId, resource.piiLevel<=user.maxPii, time in policy.quietHours).

Device scope: intersection of memberships (group membership → devices).

2.3 Permissions Matrix (excerpt)
Action	Sys Admin	Tenant Admin	Dev	Support	Analyst	Auditor	Owner	Manager	Viewer	Caregiver	Field Tech	Guest
Login mobile	✓	✓	✓*	✓	✓	✓	✓	✓	✓	✓	✓	✓
Pair/Claim Device	—	✓	✓*	—	—	—	✓	✓	—	—	✓	—
View Telemetry/History	✓	✓	✓*	✓	✓	✓	✓	✓	✓	✓	masked	TTL
Run Commands	✓	✓	✓*	—	—	—	✓	✓	—	limited	diagnostics	—
Change Settings/Thresholds	—	✓	✓*	—	—	—	✓	✓	—	—	—	—
DFU/OTA from app	—	✓	✓*	—	—	—	✓	✓	—	—	✓	—
Manage Users & Roles	✓	✓	—	—	—	—	—	—	—	—	—	—
Acknowledge/Clear Alarms	✓	✓	✓*	✓	—	read	✓	✓	—	limited	—	—
Export CSV	✓	✓	✓	✓	✓	✓	✓	✓	✓	✓	—	—
Delete/Unclaim Device	—	✓	✓*	—	—	—	✓	—	—	—	—	—

* Developer role available only in debug/stage tenants and gated by build flavor/feature flag.

2.4 How to Grant Access (Provisioning Flows)

Org Users

Invite by Email (Tenant Admin): create user with role, group memberships → sends deep link (axio://accept?token=...).

Bulk CSV Import: name,email,role,groups → queued invites.

SSO (Optional): OIDC/SAML; role mapped via IdP group claims.

Device Ownership

Claim Code / QR (first user becomes Owner): code in package or device advertising payload (manufacturer data).

App: Scan → Verify→ Bind to tenant → Set ownerId attribute.

Transfer Ownership: Owner → select user → confirm; app updates TB relation.

Guest Link: Owner generates time-boxed link (e.g., 24–72h) with scoping (view:telemetry, noHistoryExport).

Field Technician Access

Tenant Admin issues Service Token (time-boxed) scoped to device/group; app masks PII and logs all actions.

Caregiver/Coach

Owner/Tenant Admin shares device with Caregiver role; accepts via invite; can receive alarm pushes & add notes.

Revocation

Owner/Tenant Admin can revoke per device/group or entire account (immediate WS push to app routes for logout/gate).

3) Navigation & Feature Set (End-to-End)
3.1 Global

Auth (email+password; optional 2FA), biometric unlock, SSO optional.

Tenant Switcher (if multiple).

Role-gated routes & UI (hidden not greyed).

Search/Filter across devices/events.

Localization (i18n), Timezones, Accessibility (WCAG 2.1 AA), Light/Dark themes.

3.2 Login with Credentials

Email/password → JWT (secure storage), refresh, session management.

Device PIN/biometric re-auth for sensitive actions (DFU, share, delete).

3.3 Scanning / Settings / OTA

BLE Scanner (filters by service UUID), pair/bond, read DIS/Battery.

Schema-generated settings forms; sync to TB attributes and BLE config.

OTA: BLE DFU and TB-assigned firmware progress.

3.4 Data Monitoring & Controls

Dashboard: device cards (type, online/offline, battery, last seen).

Device Detail tabs:

Dashboard: value tiles & badges with thresholds.

Graphs: one-click pop-up chart from any tile; multi-series chart.

Map: path (if GPS).

Events/Alarms: feed with ack/clear (role-gated).

Controls: schema buttons (Locate, StartSession, StartTherapy).

Settings: generated form; DFU button (role-gated).

Export: scoped CSV (selected keys + range); share sheet.

3.5 User Profile

Profile & avatar, units, theme, language.

Notifications: per code/level, channels, quiet hours.

Linked Accounts: caregivers/coaches granted access.

Privacy: data export, delete account, revoke sessions.

Security: change password, 2FA, device unlock policy.

3.6 Admin (in-app)

Fleet Dashboard with counts, filters.

Devices Table (Name, Type, Owner, Status, FW, Last Seen).

Firmware: assign by profile/group; monitor OTA progress.

Users & Roles: invite, assign roles, suspend, reset MFA.

Templates/Profiles: view JSON, assign profiles (read-only in prod; editable in stage).

Alarms Console: filter by severity/type, bulk ack (role-gated).

Audit Logs: user actions (ack, share, DFU) with timestamps.

4) Domains
4.1 Health Monitoring

int,float,json telemetry (e.g., heartRate:int, SpO2:int, skinTemp:float, geo:{lat,lon}).

Threshold-based alarms.

One-tap graph for each key; CSV export.

4.2 Remote Patient

Vitals + medicationTaken:bool, symptomNote:string.

Caregiver sharing, alarm escalation paths, consent banners.

4.3 Cattle Monitoring

geo, activityLevel:int, bodyTemp:float, optional estrusIndicator:bool.

Geofences alarms; map + trail; Locate Tag.

4.4 Smart Home

temp, humidity, motion, door, powerW.

Controls: toggleRelay, setTargetTemp, scenes.

Safety alarms (smoke/leak/door forced).

5) Schema-Driven UI

Template JSON (telemetry/layout/settings/controls/capabilities).

Widget kinds: value_tile, badge, timeseries, map, event_list, generated_form, control_bar.

Data types supported: int, float, bool, string, json, array.

Policy tags: widgets can include { "visibleFor": ["tenant.admin","owner","manager"] } for app-side gating.

6) BLE/GATT Contract

Device Info (0x180A), Battery (0x180F).

Custom Telemetry Service: Telemetry (Notify JSON/CBOR/TLV), Command (Write/NoRsp), Config (R/W), DataLog (Notify/Indicate).

DFU: Nordic or custom service.

Performance: max MTU, 2M PHY, DFU ≥ 100 KB/s (where supported).

Security: LE Secure Connections + bonding; passkey for clinical templates; drop unbonded.

7) OTA Update

BLE DFU: resume, battery checks, mandatory update gates.

TB OTA: assign firmware, device self-updates, status back to TB & app.

8) ThingsBoard CE Integration

Auth (tenant/customer), JWT.

Telemetry: HTTP/MQTT ([{ "ts":..., "values":{...}}]).

Attributes: client/server; app subscribes & applies.

WebSocket: realtime telemetry & alarms.

RPC: direct or proxy via app (BLE bridge).

Alarms: rule chains per device profile; app ack/clear → TB state.

9) Offline & Sync

Device→App buffering; DataLog pull on reconnect.

Local DB queues telemetry/events/acks (cap days/size).

Sync engine: batched, idempotent (deviceId,ts,key), retry with backoff.

10) Notification Taxonomy (excerpt)
{
  "O2_LOW": {"level":"HIGH","message":"O₂ critically low: {value}%","channels":["PUSH","IN_APP"]},
  "HR_HIGH":{"level":"MEDIUM","message":"High heart rate: {value} bpm","channels":["PUSH","IN_APP"]},
  "GEOFENCE_EXIT":{"level":"HIGH","message":"{name} left safe zone at {time}","channels":["PUSH","IN_APP","EMAIL"]},
  "BATTERY_LOW":{"level":"MEDIUM","message":"{name} battery {value}%","channels":["IN_APP"]},
  "FW_UPDATE_SUCCESS":{"level":"LOW","message":"Updated to v{version}","channels":["IN_APP"]}
}


Levels: HIGH / MEDIUM / LOW; quiet hours; per-user prefs.

11) Implementation (Flutter)
11.1 Project Structure
lib/
  main.dart
  core/ (errors, utils, routing, theme)
  auth/ (data/domain/ui)
  ble/ (gatt, dfu, mappers)
  tb/ (api, ws, repos)
  schema/ (models, loader, renderer)
  devices/ (templates registry)
  features/
    dashboard/ graphs/ notifications/ settings/ admin/
  widgets/ (tiles/charts/forms/maps)
  storage/ (db, cache, prefs, secure)

11.2 State & Packages

Riverpod, flutter_reactive_ble, dio, web_socket_channel, drift/isar/hive, fl_chart/syncfusion, google_maps_flutter, firebase_messaging, flutter_local_notifications, flutter_secure_storage, mobile_scanner.

11.3 Models (Dart)
class TelemetryPoint { final String deviceId; final DateTime ts; final Map<String, dynamic> values; }
class DeviceTemplate { /* type, version, telemetry, layout, settings, controls, capabilities */ }
class Policy { final List<String> roles; final Map<String,dynamic>? conditions; }

11.4 Route Guards (Role Gating)

@RequireRole(["tenant.admin","owner"]) annotations (compile-time string map) + runtime check from AuthRepo.

Widgets read visibleFor policy from schema.

12) Data Contracts
12.1 Telemetry Upload (HTTP)
POST /api/v1/{device_token}/telemetry
[
  {"ts":1698435600000,"values":{"heartRate":72,"battery":95}},
  {"ts":1698435660000,"values":{"heartRate":78}}
]

12.2 Attribute Update
POST /api/v1/{device_token}/attributes
{"pulseHighThreshold":180,"oxygenLowThreshold":92}

12.3 Alarm Lifecycle

Create by rule chain → App shows →
POST /api/alarm/{id}/ack → POST /api/alarm/{id}/clear.

12.4 Access Management (App-Server API)
POST   /api/tenants/{tenantId}/invites         {email, role, groups[]}
POST   /api/invites/{token}/accept             {password|sso}
PATCH  /api/users/{userId}/roles               {roles[]}
PATCH  /api/devices/{deviceId}/share           {userId, role, ttl?}
DELETE /api/devices/{deviceId}/share/{userId}
POST   /api/devices/{deviceId}/guest-link      {ttl, scopes[]}
POST   /api/service-tokens                     {groups[], ttl, piiMask:true}

13) Security & Privacy

JWT with refresh; rotate on privilege change; secure storage.

RBAC/ABAC enforced both client (UI gating) and server (authorizer).

PII/PHI minimal; encrypted local DB; masked views for field tech; consent banners for clinical.

BLE: bonded links; rotating MAC where possible.

Firmware: SHA-256 checksum & signature verify; optional TLS pinning.

Account: device-bound session list; remote logout; 2FA; biometric unlock.

Compliance: HIPAA/GDPR/COPPA readiness; DSR export/delete; audit logs.

14) Observability

Analytics (consent-gated): screen views, feature usage.

Crash: Firebase Crashlytics.

Perf: jank frames, startup time, BLE/WS latencies.

Logs: PII-redacted; remote log level for debug builds.

Audit: role changes, shares, acks, DFU, deletes (immutable).

15) Testing Strategy

Unit: schema renderer, parsers, repos, policies, thresholds.

Integration: fake TB + BLE simulators; telemetry→alarm→notif; access gating.

Manual: BLE background modes, overnight, DFU resume, geofence.

Performance: 1Hz charts 12h; 500-device smooth list.

Security: token misuse, role bypass, BLE unauthorized.

Accessibility: TalkBack/VoiceOver flows; color contrast.

Acceptance Gates

Pass P0/P1 on min specs (Android 10, iOS 15+).

No memory growth > 50MB over 2h stream.

Access policies verified for all roles.

16) CI/CD & Release

CI: lint, tests, codegen, build artifacts per flavor.

Signing: vaulted store creds.

Flavors: DEV/STAGE/PROD; feature flags via remote config.

Release Train: weekly; hotfix lane for critical alarms.

Store: privacy nutrition, screenshots, crash-free rate gates.

17) Admin Panel (Mobile)

Login (admin roles).

Fleet Dashboard (counts, filters, search).

Devices table/list (Name, Type, User, Status, FW, Last Seen).

Device Detail (admin superset): telemetry, attributes, RPC.

Templates/Profiles: view JSON, assign profiles.

Firmware/OTA: upload/assign/status.

Users: invite/roles/device assignments.

Alarms Console: filter by severity, ack/clear.

Audit Logs: filter by user/device/action/date.

18) Sample Payload Library

Infant Sock Telemetry

{"ts":1698435600000,"values":{"pulseRate":132,"oxygenLevel":88,"movement":0,"battery":42}}


Livestock Tag Telemetry

{"ts":1698439200000,"values":{"latitude":37.7734,"longitude":-122.435,"activityLevel":2,"bodyTemp":39.3,"battery":76}}


Neurostim Settings

{
  "maxIntensity":10,
  "defaultProgram":"Relaxation",
  "sessionDurationMin":15,
  "scheduledSessions":[{"program":"Focus","time":"09:00"},{"program":"Relaxation","time":"22:00"}]
}

19) Edge Cases & Fallbacks

Dual-path telemetry (device direct + app): dedupe (deviceId, ts, key).

App killed: HIGH alerts use high-priority push; local evaluation where critical.

BLE contention: command queue; merge config writes.

Schema versioning: warn if renderer < required.

Large history: server aggregation + client downsample + virtualized lists.

Access revocation: WS push triggers immediate route guard & cache purge.

20) Risks & Mitigations

Battery drain → throttle UI, batch writes, background modes.

Alert latency → local rules for life-safety, redundant pushes.

Schema sprawl → central registry + linter, versioned templates, CI checks.

OTA failures → chunk checksums, resume, staged rollout, rollback.

Access misconfig → presets, least-privilege defaults, guided invites.

21) Definition of Done (v1.1)

GA: Health Monitoring, Infant Sock, Cattle Tag.

Beta: Remote Patient, Smart Home.

Renderer supports: value_tile, badge, timeseries, map, event_list, generated_form, control_bar.

BLE: Telemetry/Command/Config + DFU proven on one vendor.

TB: auth, device list, tel R/W, attributes, alarms WS, RPC.

Notifications: taxonomy + prefs; push + local.

Offline: 24h tested; no data loss.

Admin: fleet, alarms console, firmware status.

Security: bonding for medical, encrypted DB, token hygiene.

QA: tests/perf gates; store listing ready.

RBAC/ABAC: all roles validated; invite/share/revoke flows work.

22) Quick Developer Checklists
22.1 Add a Device Type

 Define telemetry/settings/controls.

 TB profile + rule chain.

 Template JSON → lint & version.

 (BLE) GATT mapping + parser.

 Deliver template via remote config; simulator smoke; e2e with TB.

22.2 Ship Firmware

 Upload to TB; version/notes/hash.

 Assign test cohort; monitor metrics.

 Stage rollout; rollback plan.

22.3 Access & Roles

 Invite flow (email, role, groups).

 Device share (owner→caregiver/manager/viewer).

 Guest link TTL; revoke.

 Field tech token (PII masked).

 Auditor read-only checks.

23) Minimal JSON Schemas (Abridged)

Template

{
  "$id":"https://axio/schemas/device-template.json",
  "required":["type","version","telemetry","layout","settings"],
  "properties":{
    "type":{"type":"string"},
    "version":{"type":"string"},
    "telemetry":{"type":"object","additionalProperties":{
      "type":"object","required":["dtype"],
      "properties":{"label":{"type":"string"},"unit":{"type":"string"},
        "dtype":{"enum":["int","float","string","bool","json","array"]},
        "primary":{"type":"boolean"},"meta":{"enum":["battery","location","status"]}}
    }},
    "layout":{"type":"object"},
    "settings":{"type":"object"},
    "controls":{"type":"array","items":{"type":"object"}},
    "capabilities":{"type":"object"},
    "policies":{"type":"object","additionalProperties":{"type":"array","items":{"type":"string"}}}
  }
}


Notification Map

{
  "$id":"https://axio/schemas/notif-map.json",
  "additionalProperties":{
    "type":"object","required":["level","message","channels"],
    "properties":{
      "level":{"enum":["HIGH","MEDIUM","LOW"]},
      "message":{"type":"string"},
      "channels":{"type":"array","items":{"enum":["IN_APP","PUSH","EMAIL","SMS"]}}
    }
  }
}


Access (Invite/Share)

{
  "$id":"https://axio/schemas/access.json",
  "definitions":{
    "Role":{"enum":["system.admin","tenant.admin","developer","support","analyst","auditor",
                    "owner","manager","viewer","caregiver","field.tech","guest"]},
    "Share":{"type":"object","properties":{"userId":{"type":"string"},"role":{"$ref":"#/definitions/Role"},"ttl":{"type":"integer"}}}
  }
}

24) UI Strings (i18n keys)
auth.login = Log in
auth.logout = Log out
auth.2fa = Two-factor authentication
device.status.online = Online
device.status.offline = Offline
alert.critical = Alert
alert.warning = Warning
actions.start = Start
actions.stop = Stop
settings.save = Save
dfu.update_available = Firmware update available ({version})
graph.tap_to_view = Tap any tile to view chart
export.csv_ready = CSV exported
share.invite_sent = Invitation sent
share.revoked = Access revoked

25) Glossary

TB: ThingsBoard CE · DFU: BLE Firmware Update · RPC: Remote Procedure Call · Template/Schema: JSON defining UI/data · Telemetry: time-series KV · Attributes: config/state · RBAC: Role-Based Access Control · ABAC: Attribute-Based Access Control.

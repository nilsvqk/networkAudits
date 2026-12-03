# networkAudits

Config Drift and Audit (CDA) policies for network devices: Cisco IOS and IOS XE, NX-OS, FXOS, UCS, Arista EOS,
Juniper Junos, Check Point Gaia, Palo Alto PAN-OS, and CIS and DoD STIG benchmarks. Import a policy into Gluware
Control and audit your devices' stored configurations against it.

## Concepts

- **Policy**: a named set of rules, with the access levels needed to manage it and to run it.
- **Rule**: one check. `os` limits it to one platform (`all` runs it on every device). `scope` limits it to the
  configuration sections that match (empty means the whole configuration). `severity` is CRITICAL, MAJOR, MINOR or
  INFO.
- **Expressions**: a rule's `thenExpression` holds the checks, joined by AND or OR, each an operator
  (`must_contain_regex`, `must_not_contain_regex`, `must_only_contain` and others) and its values. An IF_THEN rule
  first tests the device record or its custom fields (`ifExpression`); an IF_THEN_ELSE rule has a second set of
  checks for the devices that do not match.
- **Source**: the rules read the latest stored configuration (`LATEST`). A few rules run a show command instead
  (`commandSetResult` with a command).

## Use cases

- Compliance with a benchmark: CIS Cisco IOS 16, CIS Juniper OS 2.0.0, DoD STIG for IOS XE, Junos and PAN-OS.
- Your own standards: NTP, syslog, SNMP, banners, VTY lines, HTTP service, user names, access lists.
- Approved OS versions per device type.
- State checks: device uptime from a show command.

## Example

`CDA_PolicyExport_Sample Cisco IOS_IOSXE - Line VTY-_20250205_095207_EST.json` holds one policy, "Sample Cisco IOS/IOSXE - Line VTY", with one rule. The rule reads each `line vty` block of the
stored configuration (`scope`; `scopeSeparateResults` gives one result per block) and requires two lines in it:

```json
{
  "severity": "INFO",
  "name": "vty",
  "os": "ios",
  "source": "LATEST",
  "type": "SIMPLE",
  "description": "Only checks for the 2 lines below, ignores all others because it doesn't use the \"must only contain\" operator",
  "scopeSeparateResults": true,
  "scope": "vty.+",
  "thenExpression": {
    "condition": "AND",
    "rules": [
      {
        "id": "latestConfig",
        "field": "latestConfig",
        "type": "string",
        "input": "textarea",
        "operator": "must_contain_regex",
        "value": [
          "transport input .+",
          "exec-timeout 10"
        ]
      }
    ],
    "valid": true
  },
  "conceptItem": "IOS_LineConVty",
  "enable": true,
  "commandSetResult": {
    "type": "basicMode"
  },
  "commandSetName": "All"
}
```

Run on the two lab switches (Catalyst 9300, IOS XE 17.12.1) on 18 Nov 2026, it found both in violation, 6
violations in all, 0 device errors. On each switch every vty block has a `transport input` line and none has
`exec-timeout 10`. The V1 CSV download, the rows of one switch:

```text
Device Name,Description,Hostname,IP Address,OS,Capture Name,Capture Time,Block Name,Rule Name,Violation Type,Violation,Forbidden Line,Error Message
switch1,,switch1,192.0.2.10,IOS/IOS XE,LATEST,"6/5/2026, 6:43:49 PM",vty 0 4,vty,Required, -exec-timeout 10,
switch1,,switch1,192.0.2.10,IOS/IOS XE,LATEST,"6/5/2026, 6:43:49 PM",vty 5 15,vty,Required, -exec-timeout 10,
switch1,,switch1,192.0.2.10,IOS/IOS XE,LATEST,"6/5/2026, 6:43:49 PM",vty 16 31,vty,Required, -exec-timeout 10,
```

The JSON download gives the same per block, under `deviceResults.<device id>.ruleResults.vty`; the first block:

```json
{
  "vty 0 4": {
    "severity": "INFO",
    "evalResults": {
      "condition": "AND",
      "rules": [
        {
          "field": "latestConfig",
          "operator": "must_contain_regex",
          "result": {
            "passed": false,
            "missing": [
              "exec-timeout 10"
            ],
            "missingLines": {
              "1": true
            }
          },
          "value": [
            "transport input .+",
            "exec-timeout 10"
          ]
        }
      ],
      "passed": false
    }
  }
}
```

`missingLines` holds the index of the missing value in the rule's list (1 is `exec-timeout 10`), not a
configuration line number. The downloads were captured in the lab run of 18 Nov 2026; the switch name and the
address are replaced.

## Use it in Gluware Control

1. Open Config Drift and Audit, then Audit Policy Explorer, then **Import policies** (the boxed icon), and pick
   the file. Gluware reports the records read, successful and in error, and the policies created.

   ![The Audit Policy Explorer; the boxed icon imports policies](images/importPolicies.png)

   The new policy is in the list, not audited yet. Gluware stores a "/" in the policy name as "-":
   "Sample Cisco IOS/IOSXE - Line VTY" becomes "Sample Cisco IOS-IOSXE - Line VTY".

   ![The imported policy in the list, filtered on its name](images/importResult.png)

2. Open Device Explorer, select the devices, click **Audit Configuration** and pick the policy. Leave **Capture
   New Snapshot** unticked to audit the stored configurations. Search the policy list with the name as stored
   ("-" for "/"), or with a short part of it.

   ![The Audit Configuration dialog: Capture New Snapshot unticked, the policy picked, Start Audit](images/auditConfiguration.png)

3. Read the results: **View Results**, in the Audit Completed dialog or in the Audit Policy Explorer. **Download**
   gives one zip with the V1 CSV, the V2 CSV and the JSON.

   ![The results of Line VTY on two switches: 2 failed devices, 6 Informational violations, and Download](images/auditResults.png)

## Use it in Gluware Lab (the IDE)

*To come: whether audit policies are kept in a Gluware Lab project, or managed in Control only.*

## Custom fields some policies need

| Policy | Field | Type | Values |
|---|---|---|---|
| Standard IOS configuration Settings | DT | String | for example ROUTER (rule 6.3.3.1a tests it) |
| Standard IOS configuration Settings | Region | Enum | AMERICAS, APAC, EMEA |
| Standard IOS configuration Settings | CC | not stated in the file | |
| Sample Cisco IOS/IOSXE - Custom Fields | Region | not stated in the file | |
| Sample Cisco IOS/IOSXE - Custom Fields | Country | not stated in the file | |

Create the fields before you import Standard IOS configuration Settings: its IF conditions read Region and DT.
Without them the import creates no policy and reports: "The following Custom Fields could not be resolved: The
Enum named "Region" does not exist / The String named "DT" does not exist". Sample Cisco IOS/IOSXE - Custom Fields
imported and ran without the fields.

## What the lab showed (Gluware 6.1.94)

- A regex value is matched one line at a time: `^` anchors at each line, and `\s` or `[^!]` does not cross a line
  break.
- Literal operators compare whole trimmed lines.
- A rule with a `scope` reads each matching block with the lines under its header: Line VTY found
  `transport input` inside every `line vty` block of both switches. It reports one result per block; a rule with
  no scope reports under the block name `<ALL Standard>`.
- A false IF condition skips the device: the result shows "Excluded by IF condition", not a failure, and the device
  stays out of the compliance figure.
- A rule runs only with `"enable": true`. A policy with no enabled rule is refused at Start Audit: "does not have
  any enabled rules or the rules are using disabled command sets".
- A rule whose `os` does not match the device is skipped for that rule only: the V2 CSV shows OS-SKIPPED, the JSON
  "Excluded by IF condition". The device still counts as audited, so Skipped Devices stays 0.
- With **Capture New Snapshot** unticked, a rule that names a show command is checked against the stored
  configuration; no command runs on the device.
- A run updates each device's audit status, violation count and last audit policy in Device Explorer.
- The JSON download can hold lines of the device configuration, secret hashes included. Treat it like the
  configuration itself.

## Files

25 files: 22 exports (a list of policies) and 3 single-policy files.

| File | Policy | Rules | Platforms (rule `os`) | Format |
|---|---|---|---|---|
| `CDA_PolicyExport_Approved OS Check-_20250205_085901_EST.json` | Approved OS Check | 8 | all, ios | export (a list of policies) |
| `CDA_PolicyExport_Cisco Firepower 4100_9300 FXOS Hardening Guide v1.0.0-_20250205_090050_EST.json` | Cisco Firepower 4100/9300 FXOS Hardening Guide v1.0.0 | 19 | fxos | export (a list of policies) |
| `CDA_PolicyExport_Cisco UCS Baseline Config-_20250205_090058_EST.json` | Cisco UCS Baseline Config | 13 | ucsfi | export (a list of policies) |
| `CDA_PolicyExport_Sample Arista EOS - Global Configuration-_20250205_090119_EST.json` | Sample Arista EOS - Global Configuration | 3 | eos | export (a list of policies) |
| `CDA_PolicyExport_Sample CheckPoint Gaia - Globals Configuration-_20250205_090127_EST.json` | Sample CheckPoint Gaia - Globals Configuration | 3 | gaia | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Access-List-_20250205_095122_EST.json` | Sample Cisco IOS/IOSXE - Access-List | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Combined Service Configuration-_20250205_095129_EST.json` | Sample Cisco IOS/IOSXE - Combined Service Configuration | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Custom Fields-_20250205_095134_EST.json` | Sample Cisco IOS/IOSXE - Custom Fields | 2 | all, ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Divided Service Configuration-_20250205_095141_EST.json` | Sample Cisco IOS/IOSXE - Divided Service Configuration | 1 | all | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Export of SNMP Location-_20250205_095149_EST.json` | Sample Cisco IOS/IOSXE - Export of SNMP Location | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Globals Configuration-_20250205_095154_EST.json` | Sample Cisco IOS/IOSXE - Globals Configuration | 4 | all | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - HTTP Service Check-_20250205_095200_EST.json` | Sample Cisco IOS/IOSXE - HTTP Service Check | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Line VTY-_20250205_095207_EST.json` | Sample Cisco IOS/IOSXE - Line VTY | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Sub-interface Conditional Check-_20250205_095832_EST.json` | Sample Cisco IOS/IOSXE - Sub-interface Conditional Check | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Username Audit-_20250205_100058_EST.json` | Sample Cisco IOS/IOSXE - Username Audit | 1 | ios | export (a list of policies) |
| `CDA_PolicyExport_Sample Cisco NXOS - Globals Configuration - 2025-02-05.json` | Sample Cisco NXOS - Globals Configuration | 4 | nxos | export (a list of policies) |
| `CDA_PolicyExport_Sample Juniper JunOS - Global Standards 2025-02-05.json` | Sample Juniper JunOS - Global Standards | 4 | junos | export (a list of policies) |
| `CDA_PolicyExport_Sample Multivendor - NTP-_20250205_101047_EST.json` | Sample Multivendor - NTP | 5 | arubaos, eos, gaia, ios, junos | export (a list of policies) |
| `CDA_PolicyExport_Sample_CIS - Juniper OS Benchmark-v2.0.0.json` | CIS - Juniper OS Benchmark v2.0.0 | 118 | junos | export (a list of policies) |
| `CDA_PolicyExport_Standard IOS configuration Settings-_20250205_105247_EST.json` | Standard IOS configuration Settings | 24 | ios | export (a list of policies) |
| `CIS/ciscoIOSBenchmark.json` | CIS Cisco IOS 16 Benchmark | 80 | ios | export (a list of policies) |
| `DoD STIG/CDA_PolicyDetails_DoD STIG - JUNOS_20250110_171201_EST.json` | DoD STIG - JUNOS | 35 | junos | details (one policy) |
| `DoD STIG/CDA_PolicyDetails_DoD STIG - PANOS_20250110_150917_EST.json` | DoD STIG - PANOS | 17 | panos | details (one policy) |
| `DoD STIG/CDA_PolicyExport_DoD STIG - IOSXE-_20250110_161641_EST.json` | DoD STIG - IOSXE | 57 | ios | export (a list of policies) |
| `stateAudits/CDA_PolicyDetails_State Audit - Uptime.json` | State Audit - Uptime | 3 | asa, ios, nxos | details (one policy) |

## Verified

Each file was imported into a Gluware 6.1.94 lab and, where the lab has the platform (two Catalyst 9300 switches on
IOS XE 17.12.1), run. The Arista policy also ran on one Arista 7050 with EOS 4.27.0F on 3 Dec. Platforms with no
lab device are import-checked only.

| File | What it holds | Gluware | Date | Result |
|---|---|---|---|---|
| `CDA_PolicyExport_Approved OS Check-_20250205_085901_EST.json` | Approved OS Check, 8 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 6 skipped by IF, 2 in violation; switch 2: 6 skipped by IF, 2 in violation |
| `CDA_PolicyExport_Cisco Firepower 4100_9300 FXOS Hardening Guide v1.0.0-_20250205_090050_EST.json` | Cisco Firepower 4100/9300 FXOS Hardening Guide v1.0.0, 19 rules | 6.1.94 | Nov 2026 | import checked only: no FXOS device in the lab |
| `CDA_PolicyExport_Cisco UCS Baseline Config-_20250205_090058_EST.json` | Cisco UCS Baseline Config, 13 rules | 6.1.94 | Nov 2026 | import checked only: no UCS device in the lab |
| `CDA_PolicyExport_Sample Arista EOS - Global Configuration-_20250205_090119_EST.json` | Sample Arista EOS - Global Configuration, 3 rules | 6.1.94 | Nov and Dec 2026 | ran, 0 device errors; switch 1: 3 skipped, other platform; switch 2: 3 skipped, other platform; the Arista switch: 3 in violation (Syslog, BANNER, NTP: the log hosts, the banner and the NTP server are sample values) |
| `CDA_PolicyExport_Sample CheckPoint Gaia - Globals Configuration-_20250205_090127_EST.json` | Sample CheckPoint Gaia - Globals Configuration, 3 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 3 skipped, other platform; switch 2: 3 skipped, other platform |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Access-List-_20250205_095122_EST.json` | Sample Cisco IOS/IOSXE - Access-List, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 in violation; switch 2: 1 in violation |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Combined Service Configuration-_20250205_095129_EST.json` | Sample Cisco IOS/IOSXE - Combined Service Configuration, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 in violation; switch 2: 1 in violation |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Custom Fields-_20250205_095134_EST.json` | Sample Cisco IOS/IOSXE - Custom Fields, 2 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 in violation, 1 compliant; switch 2: 1 in violation, 1 compliant |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Divided Service Configuration-_20250205_095141_EST.json` | Sample Cisco IOS/IOSXE - Divided Service Configuration, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 compliant; switch 2: 1 compliant |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Export of SNMP Location-_20250205_095149_EST.json` | Sample Cisco IOS/IOSXE - Export of SNMP Location, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 in violation; switch 2: 1 compliant |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Globals Configuration-_20250205_095154_EST.json` | Sample Cisco IOS/IOSXE - Globals Configuration, 4 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 4 in violation; switch 2: 4 in violation |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - HTTP Service Check-_20250205_095200_EST.json` | Sample Cisco IOS/IOSXE - HTTP Service Check, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 compliant; switch 2: 1 compliant |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Line VTY-_20250205_095207_EST.json` | Sample Cisco IOS/IOSXE - Line VTY, 1 rule | 6.1.94 | Nov and Dec 2026 | ran, 0 device errors; switch 1: 1 in violation; switch 2: 1 in violation; again on 3 Dec in another organisation: the same 6 violations |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Sub-interface Conditional Check-_20250205_095832_EST.json` | Sample Cisco IOS/IOSXE - Sub-interface Conditional Check, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 compliant; switch 2: 1 compliant |
| `CDA_PolicyExport_Sample Cisco IOS_IOSXE - Username Audit-_20250205_100058_EST.json` | Sample Cisco IOS/IOSXE - Username Audit, 1 rule | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 1 in violation; switch 2: 1 in violation |
| `CDA_PolicyExport_Sample Cisco NXOS - Globals Configuration - 2025-02-05.json` | Sample Cisco NXOS - Globals Configuration, 4 rules | 6.1.94 | Nov 2026 | import checked only: no NX-OS device in the lab |
| `CDA_PolicyExport_Sample Juniper JunOS - Global Standards 2025-02-05.json` | Sample Juniper JunOS - Global Standards, 4 rules | 6.1.94 | Nov 2026 | import checked only: no Junos device in the lab |
| `CDA_PolicyExport_Sample Multivendor - NTP-_20250205_101047_EST.json` | Sample Multivendor - NTP, 5 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 4 skipped, other platform, 1 in violation; switch 2: 4 skipped, other platform, 1 in violation |
| `CDA_PolicyExport_Sample_CIS - Juniper OS Benchmark-v2.0.0.json` | CIS - Juniper OS Benchmark v2.0.0, 118 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 118 skipped, other platform; switch 2: 118 skipped, other platform |
| `CDA_PolicyExport_Standard IOS configuration Settings-_20250205_105247_EST.json` | Standard IOS configuration Settings, 24 rules | 6.1.94 | Nov 2026 | not run: the import needs the custom fields Region (Enum) and DT (String), which the lab organisation does not have |
| `CIS/ciscoIOSBenchmark.json` | CIS Cisco IOS 16 Benchmark, 80 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 57 in violation, 23 compliant; switch 2: 54 in violation, 26 compliant |
| `DoD STIG/CDA_PolicyDetails_DoD STIG - JUNOS_20250110_171201_EST.json` | DoD STIG - JUNOS, 35 rules | 6.1.94 | Nov 2026 | import checked only: no Junos device in the lab |
| `DoD STIG/CDA_PolicyDetails_DoD STIG - PANOS_20250110_150917_EST.json` | DoD STIG - PANOS, 17 rules | 6.1.94 | Nov 2026 | import checked only: no PAN-OS device in the lab |
| `DoD STIG/CDA_PolicyExport_DoD STIG - IOSXE-_20250110_161641_EST.json` | DoD STIG - IOSXE, 57 rules | 6.1.94 | Nov 2026 | ran, 0 device errors; switch 1: 56 in violation, 1 compliant; switch 2: 55 in violation, 2 compliant |
| `stateAudits/CDA_PolicyDetails_State Audit - Uptime.json` | State Audit - Uptime, 3 rules | 6.1.94 | Nov 2026 | not run: the import fails with "One or more command sets failed" |

Run 18 and 19 Nov 2026 in three runs: the files as published, the fixed files, and the three files whose rules had no enable key. Each row shows the run of the file as it stands here.

Questions: support@gluware.com

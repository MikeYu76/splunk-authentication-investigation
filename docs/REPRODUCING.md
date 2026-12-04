# Reproducing the Investigation

The report describes a controlled Windows 11 lab. The sample files here are **synthetic examples** created to demonstrate the repository queries; they are not raw event exports from the investigation.

## Lab assumptions

- A Windows 11 lab host generates Security events 4624, 4625, 4720, and 4732.
- Sysmon records process creation (Event ID 1) and file creation (Event ID 11).
- The Splunk searches in `spl/` expect data in `index=main`.
- Security events use fields such as `EventCode`, `Account_Name`, `Target_Account`, and `Group_Name`.
- Sysmon events use `EventID`, `User`, `CommandLine`, `Image`, `ParentImage`, and `TargetFilename`.
- Sample timestamps are UTC. The examples use the lab host `WIN-LAB-01`, the administrator `splunkadmin`, and the created account `soclab`.

Splunk add-ons and input formats can expose different field names. Normalize or alias fields to the names above before running these searches. These examples do not represent a complete Windows or Sysmon event schema.

## Sample files

- [Windows Security events](../samples/windows-security-events.jsonl): successful and failed logons, account creation, and group membership.
- [Sysmon events](../samples/sysmon-events.jsonl): `whoami`, `hostname`, and `ipconfig` process events, plus creation of `lab.ps1`.

Every record has `is_synthetic: true` so it remains identifiable if copied elsewhere.

## Ingest and run

1. In an isolated Splunk lab, use **Add Data → Upload** to upload each JSONL file.
2. Choose JSON as the source type. Preview the events and confirm the JSON keys are extracted. Use automatic timestamp extraction and verify that the ISO 8601 `timestamp` value appears as the event time. See [Splunk source type and timestamp settings](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.6/configure-source-types/manage-source-types).
3. Send the files to a lab index. The searches currently use `index=main`; if you choose another index, replace that value in the SPL files.
4. Set the search time range to include **December 2, 2026 UTC**, or choose **All time**. The sample events are older than Splunk's common default time window.
5. Run the corresponding searches from `spl/`.

### Expected sample results

These counts are derived from the included synthetic records; they have not been run against a live Splunk instance. They assume each sample file is ingested once, the expected fields are extracted, and the search time range includes the sample timestamps.

| SPL file | Expected events |
| --- | ---: |
| `4624-successful-logon.spl` | 1 |
| `4625-failed-logon.spl` | 1 |
| `4720-4732-account-management.spl` | 2 |
| `endpoint-activity-analysis.spl` | 3 |
| `file-creation-analysis.spl` | 1 |
| `timeline-correlation.spl` | 8 |

For the report's original findings, use the PDF as the source of recorded results. The synthetic samples are only for demonstrating query behavior. Keep them separate from operational data; they are small teaching examples, not a detection benchmark or proof that the activity is malicious.

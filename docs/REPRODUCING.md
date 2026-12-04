# Reproducing the Investigation

The report describes a controlled Windows 11 lab. The sample files here are **synthetic examples** created to demonstrate the repository queries; they are not raw event exports from the investigation.

## Lab assumptions

- A Windows 11 lab host generates Security events 4624, 4625, 4720, and 4732.
- Sysmon records process creation (Event ID 1) and file creation (Event ID 11).
- The Splunk searches in `spl/` expect the data in `index=main`.
- Security events use fields such as `EventCode`, `Account_Name`, `Target_Account`, and `Group_Name`.
- Sysmon events use `EventID`, `User`, `CommandLine`, `Image`, `ParentImage`, and `TargetFilename`.
- Sample timestamps are UTC. The examples use the lab host `WIN-LAB-01`, the administrator `splunkadmin`, and the created account `soclab`.

Splunk add-ons and input formats can expose different field names. Normalize or alias fields to the names above before running these searches. These examples do not represent a complete Windows or Sysmon event schema.

## Sample files

- [Windows Security events](../samples/windows-security-events.jsonl): successful and failed logons, account creation, and group membership.
- [Sysmon events](../samples/sysmon-events.jsonl): `whoami`, `hostname`, and `ipconfig` process events, plus creation of `lab.ps1`.

Every record has `is_synthetic: true` so it remains identifiable if copied elsewhere.

## Ingest and run

1. Use an isolated Splunk lab. Upload both JSONL files as JSON data and place them in `main`, or change `index=main` in the SPL files to match your lab index.
2. Configure the timestamp field as the event time using the `timestamp` value. Confirm that JSON keys are extracted as fields.
3. Run the corresponding searches from `spl/`. They should return the example event types and values above.
4. For the report's original findings, use the PDF as the source of the recorded results; the synthetic sample data is only for demonstrating query behavior.

Keep the synthetic samples separate from operational data. They are small teaching examples, not a detection benchmark or proof that the activity is malicious.

# Splunk SPL — SOC Detection Queries

> Starter detection searches in Splunk Search Processing Language (SPL). Adjust `index`, `sourcetype` and field names to your environment.

## Authentication

### Brute force — many failed logons from one source

```spl
index=windows EventCode=4625
| stats count by src_ip, Account_Name
| where count > 10
| sort -count
```

### Password spraying — one password, many accounts

```spl
index=windows EventCode=4625
| bucket _time span=10m
| stats dc(Account_Name) as accounts_tried by src_ip, _time
| where accounts_tried > 10
```

### Successful logon after repeated failures (possible compromise)

```spl
index=windows (EventCode=4625 OR EventCode=4624)
| transaction Account_Name maxspan=5m
| search EventCode=4625 EventCode=4624
| table _time, Account_Name, src_ip
```

### Linux SSH failed logins

```spl
index=linux sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip, user
| where count > 5
| sort -count
```

## Account & Privilege

### New account created then added to a privileged group

```spl
index=windows (EventCode=4720 OR EventCode=4728 OR EventCode=4732)
| transaction Account_Name maxspan=10m
| table _time, Account_Name, EventCode
```

### Admin logon tracking

```spl
index=windows EventCode=4672
| stats count by Account_Name, _time
| sort -_time
```

## Suspicious Execution

### Office app spawning a shell (macro malware)

```spl
index=windows EventCode=4688
| search ParentProcessName IN ("*winword.exe","*excel.exe","*outlook.exe")
  New_Process_Name IN ("*cmd.exe","*powershell.exe","*wscript.exe","*mshta.exe")
| table _time, host, ParentProcessName, New_Process_Name, Process_Command_Line
```

### Encoded PowerShell

```spl
index=windows EventCode=4688 Process_Command_Line="*-enc*" OR Process_Command_Line="*-EncodedCommand*"
| table _time, host, Account_Name, Process_Command_Line
```

## Log Tampering

### Security log cleared

```spl
index=windows EventCode=1102
| table _time, host, Account_Name
```

## Exfiltration / Network

### Large outbound data transfer

```spl
index=network sourcetype=firewall action=allowed direction=outbound
| stats sum(bytes_out) as total by src_ip, dest_ip
| where total > 500000000
| sort -total
```

### Beaconing — regular connections to one destination

```spl
index=network
| bucket _time span=1m
| stats count by src_ip, dest_ip, _time
| eventstats avg(count) as avg, stdev(count) as sd by src_ip, dest_ip
| where sd < 2 AND avg > 1
```

## Useful SPL commands

| Command | Use |
|---|---|
| `stats` | Aggregate (count, sum, dc, avg) |
| `timechart` | Time-series chart |
| `top` / `rare` | Most / least common values |
| `transaction` | Group related events |
| `rex` | Regex field extraction |
| `eventstats` | Stats added back to each event |
| `bucket` | Group time into spans |
| `where` | Filter after stats |

> Turn these into **saved searches / alerts** and feed the results into dashboards. Tune thresholds to your baseline to cut false positives.

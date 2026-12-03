# Network Security

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/network-forensics/network-security). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Network defence and packet investigation. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Network_Security_Writeup.pdf)

## Executive summary

The report separates SNMP protocol/version evidence, FTP brute-force investigation and networking theory. SNMPv1 observed in the capture is distinct from SNMPv3 as the newer protocol.

## Scope and evidence

- Evidence source: Screenshots of SNMP and FTP captures.
- Original report: linked above; preserved unchanged.

## Investigation approach

Filter by protocol; inspect packet fields and conversation endpoints; distinguish authentication attempts from successful sessions; record frame references.

## Defensive interpretation

Prefer protected management protocols and encrypted authentication; investigate repeated FTP failures alongside server logs.

## Limitations and confidence

Fifteen screenshots; original PCAP files unavailable; platform submissions are not all verified.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.

Practical 1 — Check total events

index=\*

| stats count





Practical 2 — Events by sourcetype

index=\*

| stats count by sourcetype





Practical 3 — Identify log source and host

index=\*

| stats count by host source sourcetype

| sort - count





Practical 4 — Allowed and blocked traffic

index=\*

| stats count by Action





Practical 5 — Find top 10 source IPs

index=\*

| stats count by SourceIP

| sort - count

| head 10





Practical 6 — Find top source IP

index=\*

| stats count by SourceIP

| sort - count

| head 1





Practical 7 — Analyse traffic from suspicious source IP

index=\* SourceIP="10.20.2.25"

| stats count by Action DestinationIP

| sort - count





Practical 8 — Destination IP activity

index=\* SourceIP="10.20.2.25"

| stats count by DestinationIP

| sort - count





Practical 9 — Destination IP and action analysis

index=\* SourceIP="10.20.2.25"

| stats count by DestinationIP Action

| sort - count





Practical 10 — Inspect suspicious destination event

index=\* DestinationIP="45.148.10.131"

| table \_time SourceIP DestinationIP Action \_raw





Practical 11 — Search suspicious domain

index=\* "m1crosoftsupport.co"

| table \_time SourceIP DestinationIP URL Action





Alternative query if the URL field is extracted:

index=\* URL="\*m1crosoftsupport.co\*"

| table \_time SourceIP DestinationIP URL Action





Practical 12 — Source IP activity by destination and application

index=\* SourceIP="10.20.2.25"

| stats count by DestinationIP Action Application

| sort - count





Practical 13 — Inspect suspicious destination details

index=\* DestinationIP="45.148.10.131"

| table \_time SourceIP DestinationIP DestinationPort URL Action Application Protocol Rule





Practical 14 — Source IP activity timeline

index=\* SourceIP="10.20.2.25"

| table \_time DestinationIP DestinationPort URL Action Application

| sort \_time





Practical 15 — Activity after suspicious connection

index=\* SourceIP="10.20.2.25"

| where \_time >= strptime("2026-12-30 13:29:06","%Y-%m-%d %H:%M:%S")

| stats count by DestinationIP URL Action

| sort - count





Practical 16 — Identify devices accessing suspicious domain

index=\* "m1crosoftsupport.co"

| stats count by SourceIP DestinationIP Action





Practical 17 — Firewall allowed and blocked summary

index=\*

| stats count by Action

| sort - count





Practical 18 — Investigate blocked traffic

index=\* Action="blocked"

| table \_time SourceIP DestinationIP DestinationPort URL Application Protocol Rule





Practical 19 — Investigate blocked device activity

index=\* SourceIP="10.20.2.17"

| table \_time SourceIP DestinationIP URL Action Application

| sort \_time





Practical 20 — All blocked devices summary

index=\* Action="blocked"

| stats count by SourceIP DestinationIP URL

| sort - count





Practical 21 — Compare suspicious devices

index=\*

| search SourceIP="10.20.2.25" OR SourceIP="10.20.2.17"

| stats count by SourceIP Action

| sort SourceIP





Practical 22 — Final firewall security summary

index=\*

| stats count by SourceIP Action

| sort SourceIP


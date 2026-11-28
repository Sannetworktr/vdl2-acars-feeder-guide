
VDL2 / ACARS Feeder Guide
Share decoded VDL Mode 2 messages, including authorized ACARS traffic carried over VDL2.

Set up your station
Use a VHF-capable receiver and a VDL2 decoder such as dumpvdl2. Check the local decoder output, then normalize each valid message into a timestamp, frequency in hertz and at least one permitted message field. The ingest endpoint accepts normalized snapshots.
Sign in to SAN Network and open the member API Center. Create a key scoped to vdl2.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/vdl2

Content type application/json

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Payload structure
The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

{"now":0,"messages":[{"timestamp":0,"frequency":136975000,"protocol":"AVLC"}]}
The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@vdl2.json' \
  'https://www.sannetwork.net/api/contribute/vdl2'
Verify and troubleshoot
Use the VDL2 / ACARS coverage tab for this feed. ACARS transported over VDL2 belongs in the same feed. Mark such records with kind: "ACARS" when your decoder explicitly identifies them.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.






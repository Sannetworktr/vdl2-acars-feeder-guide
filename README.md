# VDL2 / ACARS Feeder Guide

## Connect, verify and claim

1. Open [Feed Data](https://www.sannetwork.net/join?lang=en#data-feed) and choose the VDL2 / ACARS card, or open [Stations](https://www.sannetwork.net/member?lang=en&service=vdl2#stations) directly. Sign in to your SAN account.
2. Name the receiver, choose the applicable receiver or setup option, accept the Data Supply Declaration, and create the sending connection. Apply the generated setup on your receiver and keep your existing feed destinations. Create a separate connection for each receiver and data type.
3. After SAN accepts the first real upload for that connection, select **Claim this station**. Save the station country, coordinates, height above mean sea level, receiver and system. Repeat for each station you want to connect.
4. The Stations map opens at country scale and shows each claimed station as a red ring at its registered location. The map displays station centres, while aircraft, vessels and other observations are available in their respective views.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Run the small uploader

Download [san-radio-feeder.py](https://www.sannetwork.net/san-radio-feeder.py); Python 3 only. It prompts for your sending key without echoing it. Your existing decoder must produce the normalized JSON contract below; the uploader does not decode IQ or automatically convert arbitrary decoder output.

```sh
python3 san-radio-feeder.py --service vdl2 --input decoded-vdl2.json
```

The file must contain current real messages; frequency is in Hz and timestamps are Unix seconds. The uploader sends changed snapshots and retries without changing your other feeds.

Share decoded VDL Mode 2 messages, including authorized ACARS traffic carried over VDL2.


## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/vdl2`

Content type `application/json`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

### Payload structure

The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

```json
{"now":0,"messages":[{"timestamp":0,"frequency":136975000,"protocol":"AVLC"}]}
```

The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@vdl2.json' \
  'https://ingest.sannetwork.net/api/contribute/vdl2'
```

## Verify and troubleshoot

Use the VDL2 / ACARS coverage tab for this feed. ACARS transported over VDL2 belongs in the same feed. Mark such records with `kind: "ACARS"` when your decoder explicitly identifies them.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.

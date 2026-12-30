# lango.sh integrations

Other apps can add words to your [lango.sh](https://lango.sh) dictionary.

There are no ready-made integrations yet.

To disconnect an app, open <https://lango.sh/link/>, sign in and find it under "Connected apps".

## For developers

Any app can connect: there is nothing to register. You need `curl`, `jq` and a lango.sh account.

1. Get a code. `client_id` is the name of your app.

   ```bash
   API=https://api.lango.sh/api/integrations/v1
   APP="Word Notes"
   CODES=$(curl -s "$API/device/code" --data-urlencode "client_id=$APP")
   jq . <<< "$CODES"
   ```

2. Open `verification_uri_complete` from the answer, sign in and press "Connect".

3. Get the key. This asks every 5 seconds until you decide.

   ```bash
   while sleep 5; do
     ANSWER=$(curl -s "$API/device/token" \
       -d grant_type=urn:ietf:params:oauth:grant-type:device_code \
       -d "device_code=$(jq -r .device_code <<< "$CODES")" \
       --data-urlencode "client_id=$APP")
     [ "$(jq -r .error <<< "$ANSWER")" = authorization_pending ] || break
   done
   jq . <<< "$ANSWER"
   KEY=$(jq -r .access_token <<< "$ANSWER")
   ```

4. Add a word. This one is Hungarian for a Spanish speaker.

   ```sh
   curl -s "$API/words" \
     -H "Authorization: Bearer $KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "target_language": "hu",
       "native_language": "es",
       "words": [{"term": "alma", "translation": "manzana"}]
     }'
   ```

   ```json
   {"items":[{"status":"created"}]}
   ```

Everything else is in the [API reference](docs/api.md).

Questions, or an integration to list here: [open an issue](https://github.com/langosh-org/integrations/issues).

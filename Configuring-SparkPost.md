__Slightly off-topic, but related to the setup of the Commons website.__

Setup documentation available at [https://github.com/r-a-y/bp-reply-by-email/wiki/SparkPost](https://github.com/r-a-y/bp-reply-by-email/wiki/SparkPost). But some steps are missing:

### List all inbound domains
```
curl -v -H "Content-Type: application/json" -H "Authorization: {api-key}" -X GET "https://api.sparkpost.com/api/v1/inbound-domains"
```

### Register inbound domain
```
curl -v -H "Content-Type: application/json" -H "Authorization: {api-key}" -X POST  "https://api.sparkpost.com/api/v1/inbound-domains" -d "{ \"domain\": \"reply.pelagios.org\" }" 
```

### Register the webhook
```
curl -v -H "Content-Type: application/json" -H "Authorization: {api-key}" -X POST "https://api.sparkpost.com/api/v1/relay-webhooks" -d "{ \"name\": \"Pelagios Commons\",\"target\": \"http://commons.pelagios.org\",\"auth_token\": \"{auth-token}\",\"match\": {\"protocol\": \"SMTP\",\"domain\": \"reply.pelagios.org\" } }" 
```

## in wp-config add
```
/** Set sparkpost authkey */
define( 'BP_RBE_SPARKPOST_WEBHOOK_TOKEN', '{auth-token}' );
```
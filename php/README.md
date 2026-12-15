# MAC Address Lookup API - PHP Package

MAC Address Lookup validates any MAC address and converts it across standard colon, dash, dot, and raw hex formats. Add addressing=true to read whether it is unicast, multicast or broadcast, and on paid plans whether it is universal or locally administered (the mark of a randomized private address). On paid plans it also becomes a MAC vendor lookup API, adding the device hardware vendor and OUI identifier.

## Installation

Install via Composer:

```bash
composer require apiverve/macaddresslookup
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Macaddresslookup\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'mac' => '00-B0-D0-63-C2-26',
    'addressing' => true
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Macaddresslookup\Client;
use APIVerve\Macaddresslookup\Exceptions\APIException;
use APIVerve\Macaddresslookup\Exceptions\ValidationException;

try {
    $response = $client->execute(['mac' => '00-B0-D0-63-C2-26', 'addressing' => true]);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "mac": "00:B0:D0:63:C2:26",
    "isValid": true,
    "vendor": "Dell Inc.",
    "oui": "00B0D0",
    "formats": {
      "colon": "00:B0:D0:63:C2:26",
      "dash": "00-B0-D0-63-C2-26",
      "dot": "00B0.D063.C226",
      "raw": "00B0D063C226"
    },
    "assignmentBlock": "MA-L",
    "assignmentPrefix": "00B0D0",
    "addressing": {
      "castType": "unicast",
      "isMulticast": false,
      "isBroadcast": false,
      "administration": "universal",
      "isLocallyAdministered": false
    }
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/macaddresslookup?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/macaddresslookup?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/macaddresslookup?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).

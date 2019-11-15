### 1. Vytvoření http clienta (nepovinné)
Můžeme si vytvořit http klienta. Klient musí implementovat rozhraní `\Fapi\HttpClient\IHttpClient`.
Připravené máme dva:

- `\Fapi\HttpClient\GuzzleHttpClient` (doporučeno) - vyžaduje mít nainstalovanou knihovnu guzzlehttp/guzzle
- `\Fapi\HttpClient\CurlHttpClient` - vyžaduje php extension curl

```php
$httpClient = new \Fapi\HttpClient\GuzzleHttpClient();
$httpClient = new \Fapi\HttpClient\CurlHttpClient();
```

### 2. Vytvoření FAPI factory
Pro vytvoření továrničky potřebujeme jako první agrument API url. A jako druhý argument nepovinně http klienta.
Továrnička je totiž schopná si sama vytvořit http klienta pokud mu nějakého nepředáme.

```php
$fapiClientFactory = new \Fapi\FapiClient\FapiClientFactory('https://api.fapi.cz');
```

nebo

```php
$fapiClientFactory = new \Fapi\FapiClient\FapiClientFactory('https://api.fapi.cz', $httpClient);
```

### 3. Vytvoření klient a kontrola připojení
K vytvoření klienta potřebujeme znát naše uživatelské jméno a API token. \
API token si můžeme vygenerovat přímo ve [webovém rozhraní FAPI](https://web.fapi.cz/account-settings/api-tokens).
Kde taky najdeme vaše přihlašovací jméno.
```php
$username = 'usename';
$apiToken = 'api_token';

$fapiClient = $fapiClientFactory->createFapiClient($username, $apiToken);
```

A už nám zbývá provést pouze kontrolu připojení. \
Pokud se nám nepodaří připojit k fapi, klient automaticky vyhodí vyjímku `\Fapi\FapiClient\AuthorizationException` s chybovou hláškou. 
```php
$fapiClient->checkConnection();
```

### Celá ukázka:
```php
$username = 'usename';
$apiToken = 'api_token';

$fapiClientFactory = new \Fapi\FapiClient\FapiClientFactory('https://api.fapi.cz');
$fapiClient = $fapiClientFactory->createFapiClient($username, $apiToken);

$fapiClient->checkConnection();
```



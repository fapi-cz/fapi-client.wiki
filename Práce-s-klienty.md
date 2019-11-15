Předpokladem je správně vytvořený a připojený FAPI klient. [Návod na nastavení a vytvoření FAPI klienta.](https://github.com/fapi-cz/fapi-client/wiki/Vytvo%C5%99en%C3%AD-klienta-a-kontrola-p%C5%99ipojen%C3%AD)

[API dokumentace](https://web.fapi.cz/api-doc/#api-Clients) enpointu clients.

### 1. Vytvoření klienta
Vytvoříme se klienta například Josefa Nováka.
```php
$client = $fapiClient->getClients()->create([
	'first_name' => 'Josef',
	'last_name' => 'Novák',
	'email' => 'josef.novak@example.com',
	'phone' => '+420 123 456 789',
	'company' => 'Firma s.r.o.',
	'ic' => '12345678',
	'dic' => 'CZ12345678',
	'address' => [
		'street' => 'Ulice a č.p.',
		'city' => 'Město',
		'zip' => '123 45',
		'country' => 'CZ', // kód státu dle normy ISO 3166-1
	],
	'shipping_address' => [
		'name' => 'Karel',
		'surname' => 'Novák',
		'street' => 'Ulice a č.p.',
		'city' => 'Město',
		'zip' => '123 45',
		'country' => 'CZ', // kód státu dle normy ISO 3166-1
	],
]);
```

### Úprava klienta
Josef se nám ale přestěhoval a my mu cheme upravit jak fakturační adresu tak i jeho navou emailovou adresu. 
```php
$client = $fapiClient->getClients()->update($clientId, [
	'email' => 'novak.josef@example.sk',
	'address' => [
		'street' => 'Ulice a č.p.',
		'city' => 'Nové město',
		'zip' => '54321',
		'country' => 'SK', // kód státu dle normy ISO 3166-1
	],
]);
```

### Zobrazení klienta
Pokud známe ID našeho klienta můžeme si jeho data nechat zobrazit.
```php
$client = $fapiClient->getClients()->find($clientId);

//další práce s daty klienta
```

### Vyhledávání
Pokud přesně nevíme s kterým klientem budeme chtít pracovat a hledáme klienta například podle jména.
```php
$clients = $fapiClient->getClients()->findAll([
	'order' => 'first_name DESC', // řazení podle křesního jméne sestupně
	'search' => 'novak', // fulltextové vyhledávání
	'limit' => 10, // mašímální počet vrácených záznamů
]);

foreach ($clients as $client) {
	echo $client['email'] . PHP_EOL;
	//... vlastní operace
}
```
### Smazání klienta
Klienta lze smazat pouze v případě, že k němu nejsou přiřazené žádné faktury. 
```php
$fapiClient->getClients()->delete($clientId);
```
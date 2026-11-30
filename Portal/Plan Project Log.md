# huidige pagina
 - Laravel-observers geven wijzigingen door aan ProjectChangeLogService.php. Die service bewaart de wijzigingen in een JSON-bestand per project. De Livewire-component ProjectLog.php haalt de logregels op via dezelfde service, sorteert en pagineert ze, en de Blade-view toont ze in een tabel.
 - de tabel gaat als volgt:
	 - timestamp
	 - email
	 - field
	 - original value
	 - new value

| onderdeel      | wat wordt gelogd                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| project        | Gewijzigde velden, zoals ordernummer, label, producten, installatiedatum, opmerkingen en Factuur verstuurd.              |
| Setup          | Toevoegen en verwijderen van setups, en wijzigingen aan velden zoals naam, certificaat en netwerkinstellingen.           |
| Contactpersoon | Toevoegen en verwijderen van contacten, en wijzigingen aan bijvoorbeeld naam, e-mailadres, hoofdcontact en logintoegang. |
| kleurcode      | Toevoegen, wijzigen en verwijderen van kleurcodes.                                                                       |
# overzetten naar een database ipv .json
- database table hebben met rows die overeenkomen met de tabel die nu op de log pagina staan. 
- Kan observer ook gebruikt worden met een CRUD samenstelling? zo niet, zou je elke keer een POST request mee moeten sturen denk ik. 
- Livewire is waarschijnlijk niet meer nodig, gezien er op de log pagina zelf alleen maar het log gezien wordt en deze niet live geüpdatet hoeft te worden.

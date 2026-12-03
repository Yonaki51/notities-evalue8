- sync.php haalt twee lijsten op.  Uit de VPN-database leest het de IP-adressen van de certificaten (certificates.ip). Uit de portaldatabase leest het de IP-adressen die al geregistreerd zijn (vpn_registration.vpn_ip).

- Het vergelijkt de lijsten op IP-adres. Het script checkt welke IP-adressen NIET in de portal database zitten

- het toont de aantallen. Je ziet hoeveel vermeldingen er in beide lijsten staan en hoeveel er ontbreken in het portaal. Zijn er meer dan 1.000 ontbrekende vermeldingen, dan stopt het script zonder iets toe te voegen.

- Het voegt de ontbrekende IP’s toe. Voor ieder ontbrekend IP zoekt het de bijbehorende certificaatnaam op. In de nieuwe portaalrij zet het het IP in vpn_ip, de volledige naam in player_name en een ingekorte versie van de naam in dbname. Bijvoorbeeld: e-poc_demo123 blijft e-poc_demo123 in player_name en wordt demo in dbname.


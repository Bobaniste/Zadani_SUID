Použitá zranitelnost byla PATH hijacking v kombinaci se SUID binárkou, která spouštěla externí program bez použití absolutní cesty. Útočník mohl vložit vlastní binární soubor do cesty a zajistit jeho spuštění s root právy.

Rozdíl mezi UID a EUID je v tom, že UID označuje reálného uživatele, zatímco EUID určuje efektivní práva procesu. U SUID programů je EUID nastaven na vlastníka souboru (root), což umožňuje zvýšená oprávnění.

Jako administrátor bych zabránil útoku používáním absolutních cest k binárkám, sanitizací proměnné PATH v privilegovaných programech a vyhýbáním se spouštění externích příkazů z prostředí uživatele. Dále by bylo vhodné minimalizovat použití SUID a nahradit ho bezpečnějšími mechanismy.

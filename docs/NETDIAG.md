# Ideiglenes netdiag szerver

A `netdiag` stack a `docker.ananasz.hu/netdiag-server:0.1.0` image-et futtatja.
A kliens és a szerver közös HMAC-kulccsal hitelesít; nincs webes felület vagy TLS.
Az nginx a `nas-bridge` hálózaton továbbítja a 9550/UDP streamet és a 9550/TCP
throughput burstöket a szervernek (`base/configs/streams.conf`). Nincs adatvolume.

## Indítás

1. Másold a repó fájljait a NAS-ra a [deploy leírás](DEPLOYMENT.md#fájlok-másolása) szerint.
2. Cloudflare: `netdiag.ananasz.hu` A rekord a NAS publikus IPv4-címére, **DNS only** módban.
   Tanúsítvány nem kell. A routeren továbbítsd a **9550/TCP és 9550/UDP** portot
   a NAS azonos portjára, és engedélyezd a forgalmat az érintett tűzfalakon.
3. A NAS-on:

   ```sh
   cd /opt/compose/netdiag
   cp .env.example .env
   chmod 600 .env
   openssl rand -hex 32
   # A kapott érték a .env NETDIAG_KEY mezőjébe; ne maradjon üresen.
   docker login docker.ananasz.hu
   docker compose config --quiet
   docker compose pull
   docker compose up -d
   docker compose logs --tail 20
   ```

   Alapértelmezésben legfeljebb 8 párhuzamos stream session engedélyezett
   (`NETDIAG_MAX_SESSIONS`). A `NETDIAG_SIMULATE` szándékosan nincs beállítva.
4. Az nginx új hostportjai miatt újra kell hozni a konténert; a reload önmagában kevés:

   ```sh
   cd /opt/compose/base
   docker compose run --rm --no-deps nginx -t
   docker compose up -d nginx
   ```

## Kliens és ellenőrzés

A Windows kliens `netdiag.yaml` fájljában:

```yaml
server:
  enabled: true
  address: netdiag.ananasz.hu:9550
  key: "a NAS .env NETDIAG_KEY értéke"
```

Külső hálózatról indíts rövid mérést: `netdiag run -d 1m`. A szerver logjában
`auth=true`, sessionindulás és burstök jelenjenek meg; a riportban mindkét irányú
UDP stream és TCP le-/feltöltés legyen. Egy sikeres TCP-portteszt az UDP működését
még nem igazolja. A gépek órája legyen szinkronban (a hitelesítés legfeljebb ±1 óra eltérést enged).

LAN-méréshez a cím lehet a NAS helyi IPv4-címe is, `:9550` porttal.
Ha a router nem támogat hairpin NAT-ot, belülről használj helyi címet vagy split DNS-t.
A NAS-sal azonos LAN-on futtatott mérés a helyi hálózatot vizsgálja; az internetkapcsolat
vizsgálatához a kliens és a szerver külön internetkapcsolaton legyen.

## Leállítás a diagnosztika végén

```sh
cd /opt/compose/netdiag
docker compose down
```

Zárd vissza a router/tűzfal 9550/TCP és 9550/UDP szabályait. Az nginx a leállított
stack mellett is elindul, mert a konténer nevét kapcsolatkor oldja fel.
Teljes eltávolításkor töröld a két netdiag `server` blokkot a `streams.conf` fájlból,
a két 9550-es portot a `base/compose.yml` fájlból és a DNS-rekordot, majd futtasd
újra az nginx-tesztet és a `docker compose up -d nginx` parancsot.

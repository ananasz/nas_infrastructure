# GeoPulse: helyelőzmények a telefonról

A [GeoPulse](https://github.com/tess1o/geopulse) saját üzemeltetésű Google Timeline-csere: a telefonon futó
követőapp néhány percenként elküldi a pozíciót a `https://geo.ananasz.hu` címre, a GeoPulse ebből
megállókat és utakat épít, címet keres hozzájuk, és naptár/térkép/statisztika nézetben mutatja.
Az adat csak a NAS-on van. Telepítés: [DEPLOYMENT](DEPLOYMENT.md#geopulse).

A webes felületre Autheliával lehet belépni. A telefonos appok nem így lépnek be: minden apphoz
a GeoPulse-ban egy **GPS-forrás** tartozik, saját felhasználónévvel/jelszóval vagy tokennel.
Ha a telefon elveszik, csak azt a forrást kell törölni.

## Melyik app?

| Telefon | Javasolt app | Másik lehetőség |
| --- | --- | --- |
| Android | OwnTracks (Play Store / F-Droid) | GPSLogger, Colota |
| iPhone | OwnTracks (App Store) | Overland |

Az OwnTracks mindkét rendszeren működik, és kevés akkut fogyaszt: mozgás közben gyakrabban,
álló helyzetben ritkán küld. HTTP módban kell használni, MQTT-bróker nincs telepítve.

## Beállítás OwnTracksszel

1. Böngészőben `https://geo.ananasz.hu` → GPS Sources (Location Sources) → új forrás, típusa **OwnTracks**,
   kapcsolat **HTTP**. Adj meg egy felhasználónevet (pl. a telefon nevét) és egy erős jelszót.
2. A telefonon OwnTracks → Preferences (Settings) → Connection:
   - Mode: **HTTP**
   - Host / URL: `https://geo.ananasz.hu/api/v1/gps/ingest/owntracks`
   - Identification / Authentication: bekapcsolva, az 1. lépés felhasználóneve és jelszava
   - Device ID: tetszőleges rövid név
3. Engedélyek:
   - Android: helyhozzáférés „Mindig engedélyezve”, az akkumulátor-optimalizálás kikapcsolva
     az OwnTracksre (különben a rendszer leállítja a háttérben).
   - iPhone: Location „Always”, Precise bekapcsolva, Background App Refresh engedélyezve.
4. Monitoring mód: **Significant** (alapértelmezés, takarékos) vagy **Move** (sűrűbb, pontosabb útvonal, több akku).
5. Ellenőrzés: az appban a felhő/feltöltés ikon nem jelez hibát; a GeoPulse forráslistájában megjelenik
   az utolsó pozíció ideje, néhány óra mozgás után pedig a Timeline-on a megállók és utak.

A pozíciók a telefonon sorba állnak, ha nincs net; később egyben mennek fel.
A NAS publikus címen érhető el, ezért WireGuard sem kell hozzá.

## Más appok

Mindegyiknél először a GeoPulse-ban kell létrehozni a megfelelő típusú forrást.

- **GPSLogger (Android)**: Logging details → Log to custom URL. URL
  `https://geo.ananasz.hu/api/v1/gps/ingest/gpslogger`, method `POST`, header `Content-Type: application/json`,
  Basic Authentication a forrás adataival. A body sablonját a GeoPulse forrásoldala mutatja.
- **Overland (iPhone)**: Receiver Endpoint `https://geo.ananasz.hu/api/v1/gps/ingest/overland`,
  Access Token a GeoPulse által generált token.
- **Colota (Android)**: endpoint `https://geo.ananasz.hu/api/v1/gps/ingest/colota`, Basic Auth.
- **Dawarich-app**: Server URL `https://geo.ananasz.hu/api/dawarich`, API key a forrásból; a „Test Connection” gombbal ellenőrizhető.

Egyszerre egy appot használj egy telefonon, különben duplán érkeznek a pontok.

## Régi előzmények betöltése

GeoPulse → Import. Támogatott: Google Timeline (Takeout és a telefonos export), GPX, GeoJSON,
OwnTracks-export, CSV, GeoPulse ZIP.

- Android: Beállítások → Hely → Helyelőzmények (Idővonal) → **Idővonal-adatok exportálása**; a kapott
  `Timeline.json` tölthető fel. A Google az előzményeket ma már csak a telefonon tárolja,
  ezért a Takeoutban gyakran nincs benne.
- iPhone: Google Térkép → profil → Beállítások → Személyes tartalom → **Idővonal-adatok exportálása**.

A 80 MB-nál nagyobb fájlokat a felület darabolva tölti fel, nagy exportnál is működik.

## Hasznos tudnivalók

- Megosztás: a felületen ideiglenes, jelszóval védhető megosztási link készíthető, vagy más GeoPulse-felhasználóval
  (barátok) folyamatos helymegosztás. A link bármikor visszavonható.
- Immich: a GeoPulse az Immich fotóit is meg tudja jeleníteni az idővonalon; a felhasználói beállításokban
  kell megadni a `https://photos.ananasz.hu` címet és egy Immich API-kulcsot (Immich → Account Settings → API Keys).
- Új felhasználó: tedd be az Autheliában az `access_geopulse` csoportba; az első belépéskor létrejön a fiókja.
- Mentés: a NAS napi mentése tartalmazza az adatbázist ([backup](BACKUP.md)). Saját export: Export → GeoPulse ZIP.

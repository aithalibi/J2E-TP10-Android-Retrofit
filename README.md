# TP10 — Un client Android pour deux familles de services

Application Android en Kotlin qui consomme la même gestion de comptes bancaires à travers **deux transports très différents** : REST (JSON ou XML) et SOAP.

Le point clé du TP : une seule interface `BankRepository` masque les trois implémentations. L'écran ne sait pas s'il parle à Retrofit ou à ksoap2 — il appelle `list()`, `create()`, `update()`, `delete()`.

## Une abstraction, trois implémentations

| Implémentation | Transport | Capacité |
|---|---|---|
| `RestBank(xml = false)` | REST, `GsonConverterFactory` | lecture + écriture complète |
| `RestBank(xml = true)` | REST, `SimpleXmlConverterFactory` | lecture + écriture complète |
| `SoapBank` | SOAP, ksoap2 `HttpTransportSE` | `canEdit = false` |

Le sélecteur JSON / XML / SOAP de l'écran instancie simplement une autre implémentation : l'`AccountAdapter` relit `repository.canEdit` pour décider s'il propose l'édition d'une ligne. Pour SOAP, `update()` lève `UnsupportedOperationException` car le contrat `BanqueWS` ne l'expose pas — plutôt que de simuler une fonctionnalité inexistante.

## Détails d'implémentation

**Basculer de format sans dupliquer l'API** — `RestBank` déclare deux méthodes sur la même route et choisit le convertisseur à la construction :

```kotlin
@GET("api/comptes") suspend fun list(): List<Account>
@GET("api/comptes") suspend fun listXml(): AccountEnvelope   // enveloppe XML nécessaire
```

Un intercepteur OkHttp pose l'en-tête `Accept` correspondant, ce qui force la négociation de contenu côté serveur.

**SOAP sans code généré** — `SoapBank` construit les enveloppes à la main (`SoapSerializationEnvelope`, `MarshalFloat` pour les soldes), avec `implicitTypes` et sans *adornments*. La conversion des éléments `SoapObject` vers `Account` est explicite, donc lisible.

**Interface entièrement programmatique** — pas de fichier de layout : l'écran construit sa `LinearLayout`, son `RadioGroup` et sa `RecyclerView` dans `onCreate`. Ce choix évite tout couplage à un XML de mise en page, mais centralise la structuration de l'écran dans le code.

**Annulation des requêtes** — le champ `action: Job?` est annulé avant chaque rafraîchissement : changer rapidement de format n'empile pas les appels réseau ni les mises à jour d'état obsolètes.

## Prérequis

- Android SDK 35, JDK 21, wrapper Gradle fourni
- Un émulateur (API 26+) — `10.0.2.2` route vers la machine hôte
- Serveur REST : [yassineamjad/tp8](https://github.com/yassineamjad/tp8), port `8080`
- Serveur SOAP : [yassineamjad/tp13](https://github.com/yassineamjad/tp13), port `18066` (namespace `http://service.tp13.tp.com/`)

## Construire et installer

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Les deux URL sont injectées dans `BuildConfig` et surchargeables au build :

```bash
./gradlew assembleDebug \
  -PrestUrl=http://10.0.2.2:8080/ \
  -PsoapUrl=http://10.0.2.2:18066/services/ws
```

Le trafic HTTP en clair n'est autorisé que vers les alias de boucle locale, via `res/xml/network_security.xml`.

## Tests

`BankClientsTest` vérifie les clients REST (JSON et XML) et SOAP grâce à `MockWebServer` : aucun serveur réel ni émulateur n'est requis.

```bash
./gradlew test
```

## Structure

```
app/src/main/java/edu/mlia/androidbank/
├── MainActivity.kt     # écran construit en code, sélecteur de transport
├── BankRepository.kt   # contrat commun aux trois implémentations
├── RestBank.kt         # Retrofit Gson / SimpleXML + intercepteur Accept
├── SoapBank.kt         # enveloppes SOAP manuelles via ksoap2
├── Account.kt          # modèle partagé
└── AccountAdapter.kt   # liste RecyclerView, édition conditionnée par canEdit
```

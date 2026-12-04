# SchulOrdner OS – Schulmodus und Einzel-Freigaben

## Enthalten
- Schulmodus-Schalter im Schnellmenü und auf der Seite „Freigaben“.
- In der App-Bibliothek, Favoriten- und Fensteransicht werden im Schulmodus nur einzeln freigegebene Apps angezeigt.
- Seite „Freigaben“ listet installierte Apps mit separatem Schalter pro App.
- Jede App hat einen Button „Android-Berechtigungen“, der die Android-App-Detailseite öffnet. Dort können Kamera, Mikrofon, Standort, Kontakte usw. – soweit von der jeweiligen App angefordert – einzeln verwaltet werden.
- Schulmodus-Status wird über den Wear OS Data Layer zwischen Smartphone/Tablet-Launcher und Galaxy Watch übertragen. Auf der Uhr gibt es einen eigenen Umschalter.
- Einstellungen und Freigabeliste des Launchers werden lokal auf dem jeweiligen Android-Gerät gespeichert.

## Wichtige Android-Grenzen
- Der Schulmodus blendet nicht freigegebene Apps innerhalb von SchulOrdner OS aus. Er sperrt sie nicht systemweit und verhindert nicht, dass man den Launcher verlässt oder Apps über andere Android-Oberflächen öffnet.
- Eine echte Kiosk-/Gerätesperre benötigt Android Lock Task / Device Owner-Einrichtung und eine separate Geräteverwaltung. Das wird hier nicht stillschweigend aktiviert.
- Die Berechtigungsseite führt zur offiziellen Android-App-Detailseite. Android lässt Apps die Berechtigungen anderer Apps nicht direkt selbstständig umstellen. Die endgültige Auswahl bestätigt der Nutzer in Android.
- Die Uhr erhält den Schulmodus-Status; sie kann damit aber keine beliebigen anderen Wear-OS-Apps systemweit sperren.
- Phone und Tablet speichern ihre App-Freigabelisten derzeit jeweils lokal. Der Schulmodusstatus wird mit einer verbundenen Uhr synchronisiert; eine automatische Cloud-Synchronisierung der gesamten Allowlist zwischen mehreren Android-Geräten ist in diesem Update noch nicht enthalten.

## Build-Status
Der Build konnte in dieser Umgebung nicht geprüft werden: Gradle Wrapper benötigt Gradle 9.6.0 von services.gradle.org, die Umgebung hatte keinen Netzwerkzugriff (UnknownHostException). Bitte in Android Studio synchronisieren und `:app:assembleDebug` sowie `:wear:assembleDebug` ausführen.

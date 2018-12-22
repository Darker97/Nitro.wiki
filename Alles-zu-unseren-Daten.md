## Gespeicherte Daten

Einige Daten können wir nicht aus dem Netz laden sondern müssen Sie auf dem Endgerät lagern. Diese Speichern wir in JSON Files.

***
## JSON
### UniInfo
Das JSON der UniInfos besteht aus einem Array, welches mehrere Objekte enthält. Jedes Objekt besteht aus zwei Variabeln, "Name" und "Info". Beide Variabeln haben ihre Informationen als String hinterlegt.

Beispiel:
`[
    {
        "Name": "Test1",
        "Info": "Dies ist eine Test Info"
    },
    {
        "Name": "Test2",
        "Info": "Dies ist die zweite Test Info"
    }
]`

### Map
Dieses Json beinhaltet ein Array, bestehend aus mehrerer Objekten. Jedes Objekt besteht aus "title": String, "locationName": String, "latitute": dubble und "longitude": dubble

Beispiel:
`{
        "Title": "Mensa",
        "locationName": "Gebäude 11",
        "latitude": 50.5656,
        "longitude": 9.6869,
    }`

***
## Scrapper
Manche Daten müssen wir aber auch aus dem Netz laden. Dafür benutzen wir einen Web-Scrapper.
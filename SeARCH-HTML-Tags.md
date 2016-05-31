## Allgemeines
Ein SeARCH-Tag gibt dem Ersteller einer HTML5 Seite die Möglichkeit seinen Content dynamisch anzureichern. Dazu kann er einige Attribute definieren.
Ein SeARCH-Tag besteht aus bis zu drei Teilen, die an verschiedenen Stellen in den HTML5 Quellcode der Seite eingefügt werden können.
Die generelle Form ist `<search attribute="">…</search>`
Die drei Teile sind angelehnt an HTML5: `<meta name="search-head">`, `<search-section>` und `<search-link>`.

Jeder Teil eines SeARCH-Tags hat stets das Attribut `topic="text"` wobei "text" ein frei wählbarer Begriff ist, der zur Contentgenerierung verwendet werden soll.

Die vier optionalen Filter Attribute `type=""`, `mediaType=""`, `provider=""` und `licence=""` dienen der Optimierung der Suchanfrage und anschließenden Antwortauswahl.

[erlaubte Attributwerte](Attributwerte)

## SeARCH-Head
[optional]
Der `<meta name="search-head">` Teil wird _optional_ in den Header der Seite eingefügt um allgemeine Attribute für die Seite als Ganzes definieren zu können.

```html
<head>
    <meta name="search-head" topic="text">
</head>
```

oder

```html
<head>
    <meta name="search-head" topic="Programmierer" type="misc" mediaType="unknown" provider="eexcess/mendeley" licence="unknown">
</head>
```

## SeARCH-Link
Der **obligatorische** `<search-link>` Teil eines SeARCH-Tags umschließt einen Bereich, der mit Inhalt angereichert werden soll. Dieser kann hervorgehoben dargestellt werden.

```html
<body>
    <search-link topic="text"> … </search-link>
</body>
```

oder

```html
<body>
    <search-link topic="Ada" type="person" mediaType="image" provider="eexcess/mendeley" licence="unknown">Ada Lovelace</search-link>
</body>
```

## SeARCH-Section
[optional]
Der `<search-section>` Teil wird _optional_ im Body des HTML5 Quellcodes platziert und umschließt einen oder mehrere `<search-link>` Teile. Damit kann dem SeARCH-Link Teil ein erweiterter Themenbezug beiseite gestellt werden.

```html
<body>
    <search-section topic="text">
    …
    </search-section>
</body>
```

oder komplett

```html
<html>
<head>
    <meta name="search-head" topic="Programmierer" type="misc" mediaType="unknown" provider="duckduckgo" licence="unknown">
</head>
<body>
    …
    <search-section topic="Großbritannien" type="location" mediaType="unknown" provider="duckduckgo" licence="unknown">
    …
    <search-link topic="Ada" type="person" mediaType="image" provider="faroo" licence="unknown">Ada Lovelace</search-link>
    …
    </search-section>
</body>
</html>
```

## Tag
Der **komplette** SeARCH Tag schließlich besteht aus allen drei Teilen (soweit vorhanden), dabei wird der SeARCH-Link Teil am stärksten gewichtet.

Dabei akkumulieren die topics und types.
Die mediaTypes, provider und licences hingegen ersetzen sich mit zunehmender Priorität in Richtung SeARCH-Link.

## Klassen Implementierung
Es entsteht ein Objekt der Klasse SEARCHModels:

```swift
class SEARCHModels {
    private let mSearchModels:[SEARCHModel]
    
    init(searchModels:[SEARCHModel]){
        self.mSearchModels = searchModels
    }
    
    func getSearchModels()->[SEARCHModel]{
        return self.mSearchModels
    }
}

class SEARCHModel {
    static let LINK_TAG = "LINK"
    static let SECTION_TAG = "SECTION"
    static let HEAD_TAG = "HEAD"
    
    var url = String()
    var title = String()
    var index:Int!
    var tags = [String : Tag]() // String is id (link, section, head) and Tag is Tag-Object
    var filters = Filter()

}

class Tag {
    var topic = String()
    var type = String()
    
    func getValues()->[String:AnyObject]{
        return ["text":self.topic,"type":self.type]
    }
}

class Filter {
    var mediaType = String()
    var provider = String()
    var licence = String()
    
    func getValues()->[String:AnyObject]{
        return ["mediaType":self.mediaType,"provider":self.provider,"licence":self.licence]
    }
}
```

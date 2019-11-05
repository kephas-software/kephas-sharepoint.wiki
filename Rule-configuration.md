The service supports rules for automatically setting field values based on keyword matching. The `ruleSettings.json` configuration file contains the rules, which will be executed in their defined order.

```JSON
{
    "keywords": [
        {
            "match": [ "kunden", "kunde" ],
            "fields": {
                "PartnerKind": "Kunde"
            }
        },
        {
            "match": [ "lieferanten", "lieferant" ],
            "fields": {
                "PartnerKind": "Lieferant"
            }
        },
        {
            "match": [ "invoice", "rechnung", "rechnungen" ],
            "fields": {
                "DocumentKind": "Rechnung"
            }
        },
        {
            "match": [ "kephas-software.com", "kephas-software" ],
            "fields": {
                "Partner": "Kephas Software SRL"
            }
        }
    ]
}
```

* _match_: contains an array of keywords. If any of the keywords matches the document keyword, the rule fields will be added/overwritten.
* _fields_: the fields to be added/overwritten when the document keywords match the list of rule keywords.
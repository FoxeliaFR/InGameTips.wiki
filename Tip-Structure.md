# How to make an localized tips

This guide will show you how to make an localized tips.

## What is a localized tip?

A localized tip is a tip that is displayed to the player in their language. InGameTips supports multiple languages, and you can create tips in any language you want.

## Tip Structure

```json
{
  "displayTime": 5000,
  "translations": {
    "en_us": "This is a tip in English from the United States.",
    "de_de": "Dies ist ein Tipp auf Deutsch aus Deutschland.",
    "es_es": "Este es un consejo en Español de España.",
    "it_it": "Questo è un suggerimento in Italiano di Italia.",
    "fr_fr": "Ceci est une astuce en Français de France.",
    "oc_fr": "Aquò es una astúcia en Occitan de França."
  }
}
```

### displayTime

The time in milliseconds that the tip will be displayed on the screen.

One second is equal to 1000 milliseconds. <br>Here are some examples :

| Time | Milliseconds |
|------|--------------|
| 3s   | 3000         |
| 5s   | 5000         |
| 10s  | 10000        |
| 10.5s| 10500        |
| 1min | 60000        |

Is recommended to choose the display time by the tip's length. If the tip is long, you can increase the display time. For short tips, I recommend using 5000 milliseconds (5 seconds).

### translations

The translations object contains the translations of the tip in different languages. The key is the language code, and the value is the tip's text in that language. To know the language code, you can refer to the [Language Code](https://minecraft.wiki/w/Language#Languages) page on the Minecraft Wiki. <br>Here are some examples:

| Language | Code  |
|----------|-------|
| English  | en_us |
| German   | de_de |
| Spanish  | es_es |
| Italian  | it_it |
| French   | fr_fr |
| Occitan  | oc_fr |

## Frequently Asked Questions

### Am I required to support the English language?

No, you are not required to support the English language. You can create tips in any language you want. If you don't provide any english translation, if the player's language is not supported, the tip will be displayed in the first language you provided.

### Can I use only one language?

Yes, you can use only one language. If you want to create a tips data pack in only one language, you can create tips only in that language. The player's language will be ignored, and the tips will be displayed in the language you provided.
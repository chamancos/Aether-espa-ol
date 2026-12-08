# Aether en español — cambios que faltan para que compile

Revisado contra el repositorio original Zhou-Shilin/Aether el 8 de diciembre de 2026.

## El problema
El archivo ya subido, `PlatformDefaults.android.kt`, usa `AppLanguage.Spanish`,
pero en el código original ese valor no existe. El enum `AppLanguage`
(`shared/src/commonMain/kotlin/com/zhousl/aether/data/AppSettings.kt`) solo tiene:
English, SimplifiedChinese, Persian y Russian. Tal cual está, al meter el archivo
en Aether no compila.

## 1. AppSettings.kt — agregar Spanish al enum
Después del bloque de Russian (cambiando su `);` por `),`):

```kotlin
    Spanish(
        storageValue = "es",
        languageTag = "es",
    );
```

## 2. AppSettings.kt — reconocer el idioma del teléfono
En `appLanguageForTag`, antes del `else`:

```kotlin
    languageTag.startsWith("es", ignoreCase = true) -> AppLanguage.Spanish
```

## 3. SettingsScreen.kt — nombre en Ajustes
Archivo: `app/src/main/java/com/zhousl/aether/ui/SettingsScreen.kt`
En `settingsLanguageDisplayName` agregar:

```kotlin
    AppLanguage.Spanish -> stringResource(R.string.language_spanish)
```

En `settingsLanguageSubtitle` agregar:

```kotlin
    AppLanguage.Spanish -> stringResource(R.string.settings_language_spanish_interface)
```

Sin estas dos líneas, los `when` quedan incompletos y tampoco compila.

## 4. Textos (strings)
En `shared/src/commonMain/composeResources/values/strings.xml`, junto a los demás idiomas:

```xml
    <string name="language_spanish" translatable="false">Español</string>
    <string name="settings_language_spanish_interface">Spanish interface</string>
```

Y el archivo nuevo `shared/src/commonMain/composeResources/values-es/strings.xml`
con las traducciones ya hechas (preparado junto a esta nota).

## Ojo con el alcance
El archivo de textos original tiene 1,112 cadenas; `traducciones_es.txt` trae 4.
Con solo esas 4, la opción Español aparece en Ajustes, pero el resto de la app
seguiría en inglés hasta traducir las demás cadenas.

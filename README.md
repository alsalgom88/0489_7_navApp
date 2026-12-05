# Activitat 7 — Navegació Android

**CFGS DAM · Mòdul 0489 — Programació multimèdia i aplicacions mòbils**

Treballar la navegació entre pantalles amb Navigation Component.

## Objectiu didàctic

Projecte de pràctica per estudiar el codi, executar l’aplicació i completar les indicacions del professorat. Treballa en una branca pròpia per conservar el projecte original.

## Posada en marxa

| Component | Versió configurada |
|---|---|
| Android SDK (target) | 34 |
| Android SDK mínim | 29 |
| Kotlin | 1.9.24 |
| Android Gradle Plugin | 8.13.2 |
| Gradle Wrapper | 8.13 |

1. Clona el repositori amb `git clone https://github.com/alsalgom88/0489_7_navApp.git`.
2. Obre la carpeta del projecte amb Android Studio.
3. Instal·la l’SDK indicat i sincronitza el projecte amb Gradle. Utilitza un JDK compatible amb l’Android Gradle Plugin.
4. Selecciona un emulador o dispositiu compatible i executa la configuració `app`.

Per comprovar la compilació des del directori arrel:

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

A Windows, substitueix `./gradlew` per `gradlew.bat`. Les versions provenen dels fitxers de configuració del repositori; la compilació s’ha de verificar localment.

## Estructura i bones pràctiques

- `app/src/main/`: codi i recursos de l’aplicació.
- `app/build.gradle.kts`: configuració del mòdul Android.
- `gradle/libs.versions.toml`: catàleg de dependències.
- No pugis credencials, claus de signatura ni configuracions locals amb dades personals.

## Recursos relacionats

Consulta la [col·lecció de projectes del mòdul 0489](https://github.com/alsalgom88?tab=repositories&q=0489) i la [documentació oficial d’Android](https://developer.android.com/).

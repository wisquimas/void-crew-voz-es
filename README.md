# Voz en español para Void Crew

Doblaje al español de las 815 frases habladas del guion: la computadora de la nave (homúnculo), el comando METEM, las noticias, los pilotos y S4NT4. Los saludos y los emotes siguen en inglés.

El audio está grabado de antemano. Durante la partida no hay red, no hay síntesis de voz y no hay coste.

Es un mod de aficionados. No es oficial y no incluye archivos del juego.

## Cooperativo en línea

El audio es solo local. Quien juegue contigo y no tenga el mod sigue oyendo el inglés. No cambia la jugabilidad.

## Requisitos

Instala tú mismo [BepInEx 5.4.23.2 para Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.2), el archivo `BepInEx_win_x64_5.4.23.2.zip` de la release oficial de BepInEx. Este paquete no trae BepInEx.

## Instalación

1. Cierra Void Crew por completo antes de copiar nada.
2. Descomprime BepInEx 5.4.23.2 win x64 en la carpeta del juego (donde está el ejecutable). Abre el juego una vez y ciérralo, para que se cree `BepInEx\plugins`.
3. Descarga `VoidCrew-VozES.zip` desde las releases de este repositorio.
4. Copia la carpeta `VozComputadoraES` del zip a `BepInEx\plugins\VozComputadoraES`.

Tiene que quedar así:

- `BepInEx\plugins\VozComputadoraES\VozComputadoraES.dll`
- `BepInEx\plugins\VozComputadoraES\speakers.json`
- `BepInEx\plugins\VozComputadoraES\audio\Elvira`
- `BepInEx\plugins\VozComputadoraES\audio\Dalia`
- `BepInEx\plugins\VozComputadoraES\audio\Alvaro`
- `BepInEx\plugins\VozComputadoraES\audio\Jorge`

Cada carpeta de voz lleva 815 wav. Vuelve a abrir el juego.

Después del arranque, `BepInEx\LogOutput.log` debe contener el texto `callback propio instalado`.

## Voces

La configuración está en `BepInEx\config\voidcrew.voz.es.cfg`, sección `Voces`.

Los valores admitidos son `Elvira`, `Dalia`, `Alvaro` y `Jorge`.

| Hablante | Por defecto | Voz original acreditada |
| --- | --- | --- |
| Homúnculo | Elvira | Rhiannon Moushall |
| Comando METEM | Alvaro | Robin Hanna |
| Noticias | Alvaro | Robin Hanna |
| Piloto METEM | Alvaro | Robin Hanna |
| Piloto de refuerzo | Alvaro | Robin Hanna |
| S4NT4 | Alvaro | Robin Hanna |

- Elvira: mujer, España
- Dalia: mujer, México
- Alvaro: hombre, España
- Jorge: hombre, México

Cierra el juego por completo antes de editar la configuración. Volver al menú no basta.

Si una frase no tiene wav para la voz elegida, suena el inglés original. Los subtítulos no cambian.

## Quitar el mod

Borra la carpeta `BepInEx\plugins\VozComputadoraES`. Si quieres, borra también `BepInEx\config\voidcrew.voz.es.cfg`. No borres bancos, el ejecutable ni las DLL de `Managed`.

## Versión

Plugin 1.1.0. El `VozComputadoraES.dll` de esta release pesa 13824 bytes.

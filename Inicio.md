# Tabula Rasa

Tabula Rasa es una aplicación financiera **local-first** para registrar, importar y analizar finanzas personales sin convertir la base de datos local en un servicio remoto.

## Alcance actual

- Aplicación ejecutada en la máquina host.
- Backend FastAPI con SQLite y frontend React/Vite.
- Asistencia opcional de Gemini; las validaciones de GitHub Actions no consumen IA.
- La vinculación multidispositivo mediante QR queda fuera del alcance actual.
- GitHub Pages no forma parte de la estrategia del proyecto.

## Primeros pasos

1. Clona el repositorio desde [GitHub](https://github.com/Alanjavier22/Tabula-Rasa).
2. Ejecuta `menu.bat` en Windows o sigue la guía manual del [README](https://github.com/Alanjavier22/Tabula-Rasa#inicio-rapido).
3. Configura la clave de Gemini únicamente si deseas utilizar las funciones de IA.
4. Mantén la base de datos, los respaldos, los archivos `.env` y los logs fuera del repositorio.

## Documentación relacionada

- [README del proyecto](https://github.com/Alanjavier22/Tabula-Rasa/blob/main/README.md)
- [Política de seguridad](https://github.com/Alanjavier22/Tabula-Rasa/blob/main/SECURITY.md)
- [Historial de ingeniería](https://github.com/Alanjavier22/Tabula-Rasa/blob/main/HISTORIAL.md)
- [Ejecuciones de CI y CodeQL](https://github.com/Alanjavier22/Tabula-Rasa/actions)

## Regla de privacidad

Nunca publiques extractos bancarios, bases de datos, respaldos, tokens, claves API, cookies, certificados ni capturas con información financiera real. Para reportar una vulnerabilidad, utiliza el canal privado descrito en [SECURITY.md](https://github.com/Alanjavier22/Tabula-Rasa/blob/main/SECURITY.md).
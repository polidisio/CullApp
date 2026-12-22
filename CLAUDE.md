# CullApp

Desinstalador para macOS: se arrastra una `.app`, detecta sus restos por bundle ID y lo manda todo a la papelera. Objetivo: Mac App Store. Repo: github.com/polidisio/CullApp.

## Comandos

```bash
xcodegen generate
xcodebuild -project CullApp.xcodeproj -scheme CullApp -configuration Debug build
```

## Arquitectura

App en sandbox (`Sources/App`: `FileScanner` busca restos) -> XPC (`Sources/Shared/XPCProtocol.swift`) -> `PrivilegedHelper` (root) para los archivos de `/Library`.

- App `com.cullapp.CullApp`, helper `com.cullapp.CullApp.PrivilegedHelper`, servicio XPC `com.cullapp.CullAppHelper`. Si cambia uno, cambian los tres sitios que lo citan.

## Reglas del proyecto

- Nada se borra: todo va a la papelera y tras confirmación del usuario.
- Descartados porque Apple los rechaza: Finder Sync Extension y NSAppleScript con permisos de administrador.
- El helper se instala con SMJobBless.
- Enseñar el cambio a Jose antes de cada commit.

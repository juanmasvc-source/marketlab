<p align="center">
  <img src="https://raw.githubusercontent.com/juanmasvc-source/marketlab/main/public/logo/iso-marketlab.webp" alt="Logo de MarketLab" width="160" />
</p>

<h1 align="center">MarketLab</h1>

<p align="center"><b>Un mercado de predicciones de Sí o No con dinero ficticio: apuestas a lo que crees que va a pasar y ves cómo cambia la probabilidad.</b></p>

<p align="center">Hecho en el taller de Cursor (junio de 2026)</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/juanmasvc-source/marketlab/main/assets/capturas/mercados.png" alt="Lista de mercados de Sí o No con su estado y fecha de cierre, y el saldo ficticio arriba" width="860" />
</p>

## Para qué sirve

- **Mercados de Sí o No** sobre lo que puede pasar, cada uno con su probabilidad actual.
- **Gráfico de probabilidad** que muestra cómo cambia la opinión del grupo.
- **Saldo ficticio**: cada persona recibe dinero de juego al registrarse, así nadie arriesga dinero real.
- **Cuentas e historial**: inicio de sesión, posiciones de cada persona y registro de movimientos.

## Cómo se ve

<p align="center">
  <img src="https://raw.githubusercontent.com/juanmasvc-source/marketlab/main/assets/capturas/mercado.png" alt="Detalle de un mercado con su gráfico de probabilidad y los porcentajes de Sí y No" width="760" />
  <br><sub>Cada mercado muestra su probabilidad de Sí y de No.</sub>
</p>

<sub>Capturas con mercados y una cuenta inventados, en modo oscuro.</sub>

## Con qué está hecho

Next.js (App Router y Server Actions), Supabase (autenticación y base de datos con RLS), TypeScript, Tailwind CSS y shadcn/ui, con pruebas en Vitest.

## Cómo correrlo

Abre el repositorio en Cursor y ejecuta el comando de instalación de tu sistema operativo.

### macOS / Linux

```bash
bash ./scripts/unix-setup.sh
```

### Windows

```powershell
pwsh -ExecutionPolicy Bypass -File .\scripts\windows-setup.ps1
```

Si no tienes `pwsh`:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\windows-setup.ps1
```

Cuando termine, abre una terminal nueva en Cursor.

Si una ventana nueva de PowerShell sigue diciendo que no reconoce `task`, tu política de
ejecución probablemente bloquea el perfil que activa mise. Permítelo una vez para tu usuario y
abre otra ventana de PowerShell:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
```

### Ejecutar

```bash
task dev
```

Abre [http://localhost:3000](http://localhost:3000).

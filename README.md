# 🌿 GitFlow con GitHub: práctica guiada con Spring Boot

Guía de consulta para aprender y recordar **GitFlow** trabajando como en un equipo: dos developers, ramas protegidas,
Pull Requests, revisiones, conflictos, releases y hotfixes.

**Fuentes de referencia:**

- [A successful Git branching model, de Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/)
  (autor del modelo)
- [GitFlow en GitHub, de G. Mizael Mtz Hdzn (YouTube)](https://www.youtube.com/watch?v=LkYWop93S70&t=2176s)
- [GitHub Docs: reglas disponibles en los rulesets](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- [GitHub Docs: aprobación de Pull Requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)
- [Git Credential Manager: varios usuarios](https://github.com/git-ecosystem/git-credential-manager/blob/release/docs/multiple-users.md)

---

## 🧭 Índice

**Teoría**

1. [¿Qué es GitFlow?](#que-es)
2. [Ramas, origen y destino](#ramas)
3. [Convenciones del equipo](#convenciones)
4. [Versionado y tags](#versionado)

**Práctica**

5. [Equipo, reglas y recorrido](#equipo)
6. [Preparación del entorno](#preparacion)
7. [Escenario 1: primera feature](#e1)
8. [Escenario 2: Pull Request rechazado](#e2)
9. [Escenario 3: conflicto entre dos features](#e3)
10. [Escenario 4: release 1.0.0 con un bugfix](#e4)
11. [Escenario 5: hotfix 1.0.1](#e5)
12. [Escenario 6: hotfix 1.0.2 con una release abierta](#e6)
13. [Escenario 7: publicación de la release 1.1.0](#e7)

**Consulta**

14. [Recetas rápidas](#recetas)
15. [Índice de comandos](#comandos)
16. [Errores comunes y buenas prácticas](#buenas-practicas)

### ⚡ Necesito...

| Necesito...                             | Receta                          | Ejemplo completo               |
|-----------------------------------------|---------------------------------|--------------------------------|
| Crear una funcionalidad                 | [Feature](#receta-feature)      | [Escenario 1](#e1)             |
| Corregir un PR rechazado                | [PR rechazado](#receta-rechazo) | [Escenario 2](#e2)             |
| Resolver un conflicto                   | [Conflicto](#receta-conflicto)  | [Escenario 3](#e3)             |
| Publicar una versión                    | [Release](#receta-release)      | [Escenarios 4](#e4) y [7](#e7) |
| Corregir un error de producción         | [Hotfix](#receta-hotfix)        | [Escenario 5](#e5)             |
| Hacer un hotfix con una release abierta | [Hotfix](#receta-hotfix)        | [Escenario 6](#e6)             |

---

## 📚 ¿Qué es GitFlow?

**GitFlow** es un modelo de ramificación: un conjunto de reglas que define **qué ramas existen, de dónde nace cada una,
dónde se integra y cuándo se elimina**. No es un comando ni una función de Git. Técnicamente, todas son ramas normales;
lo que cambia es cómo las usa el equipo.

Usa dos **ramas principales** (permanentes) y varias **ramas de soporte** (temporales).

### 🧠 ¿Cuándo conviene usarlo?

El propio autor agregó en 2020
una [nota de reflexión](https://nvie.com/posts/a-successful-git-branching-model/#note-of-reflection-march-5-2020):

- ✅ GitFlow puede encajar bien si el software tiene **versiones explícitas** o si hay que **dar soporte a varias
  versiones** en uso.
- ⚠️ Si el equipo hace **entrega continua** (habitual en aplicaciones web), recomienda un flujo más simple, como
  **GitHub Flow**.

No es una receta universal: cada equipo elige según su contexto.

> ℹ️ El modelo básico mantiene una sola línea en producción. Dar soporte simultáneo a varias versiones (por ejemplo,
> `1.x` y `2.x`) requiere ramas de mantenimiento adicionales, que esta práctica no cubre.

### 🗺️ El gráfico del autor

![01.png](assets/current/theory/01.png)

*Gráfico de [Vincent Driessen](https://nvie.com/about/),
tomado de [su artículo](https://nvie.com/posts/a-successful-git-branching-model/).
Licencia [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/).*

El tiempo avanza de **arriba hacia abajo**. El gráfico es de 2010, así que usa otros nombres:

| En el gráfico                    | En esta guía            |
|----------------------------------|-------------------------|
| `master`                         | `main`                  |
| `release-*`                      | `release/<version>`     |
| `hotfix-*`                       | `hotfix/<version>`      |
| Nombres libres para las features | `feature/<descripcion>` |
| Tags como `1.0`                  | `v1.0.0`                |

### 🔭 El flujo resumido

```mermaid
%%{init: { 'gitGraph': { 'mainBranchOrder': 1 } } }%%
gitGraph
    commit id: "init"
    branch develop order: 2
    commit id: "base"
    branch "feature/example" order: 3
    commit id: "feature work"
    checkout develop
    merge "feature/example"
    branch "release/1.0.0" order: 4
    commit id: "version 1.0.0"
    checkout main
    merge "release/1.0.0" tag: "v1.0.0"
    checkout develop
    merge "release/1.0.0"
    checkout main
    branch "hotfix/1.0.1" order: 0
    commit id: "urgent fix"
    checkout main
    merge "hotfix/1.0.1" tag: "v1.0.1"
    checkout develop
    merge "hotfix/1.0.1"
```

> ℹ️ Los gráficos usan **Mermaid**. GitHub los dibuja automáticamente. Si tu editor muestra solo el código, necesitas
> un visor o extensión con soporte para Mermaid. Los gráficos están **simplificados**: no dibujan las ramas auxiliares
> usadas para resolver conflictos.

---

## 🌳 Ramas, origen y destino

### 🏛️ Ramas principales

Tienen vida indefinida. **Nunca se eliminan** y en esta práctica **nadie hace push directo** a ellas después de la
preparación inicial.

- **`main`**: refleja lo que está **en producción o listo para producción**. Cada integración a `main` representa una
  versión nueva y recibe un tag.
- **`develop`**: es la rama de integración. Contiene los últimos cambios terminados para la **próxima versión**.

### 🧩 Ramas de soporte

Tienen vida limitada y se eliminan al cumplir su propósito.

- **`feature/*`**: desarrolla una funcionalidad.
- **`release/*`**: prepara una versión. Se prueba y solo admite correcciones y ajustes de la versión. **No entran
  funcionalidades nuevas.**
- **`hotfix/*`**: corrige un error urgente de producción. Como nace de `main`, no arrastra los cambios de `develop` que
  aún no se han publicado.

### 🔀 Tabla de origen y destino

| Rama                               | Sale de               | Se integra a             | ¿Se elimina?         |
|------------------------------------|-----------------------|--------------------------|----------------------|
| `main`                             | — (rama inicial)      | —                        | No                   |
| `develop`                          | `main` (una sola vez) | —                        | No                   |
| `feature/*`                        | `develop`             | `develop`                | Sí                   |
| `release/*`                        | `develop`             | `main` **y** `develop`   | Sí, después de ambas |
| `hotfix/*`                         | `main`                | `main` **y** `develop`   | Sí, después de ambas |
| `hotfix/*` con una release abierta | `main`                | `main` **y** `release/*` | Sí, después de ambas |

> 📌 `develop` **no se integra directamente a `main`**. Sus cambios llegan mediante una `release/*`.

> 📌 Una **release abierta** es una rama `release/*` ya creada que todavía no ha terminado (por ejemplo, aún está
> siendo probada). Si en ese momento se necesita un hotfix, este se integra en `main` y en la **release abierta**. La
> corrección llega a `develop` cuando la release se integra en `develop`. Si `develop` la necesita antes, el hotfix
> también se integra directamente en `develop`.

Para entender mejor el caso de un `hotfix/*` **con una release abierta**, veamos el siguiente ejemplo:

1. En producción (`main`) está la versión `1.0.1`.
2. Creas `release/1.1.0` desde `develop` y empiezan las pruebas. **La release está abierta.**
3. Mientras pruebas la release, aparece un error urgente en producción.
4. Creas `hotfix/1.0.2` desde `main` y corriges el error.
5. El hotfix se integra en:
    - `main`, para corregir producción (y se crea el tag `v1.0.2`).
    - `release/1.1.0`, para que la próxima versión también tenga la corrección.
6. Cuando `release/1.1.0` supera las pruebas, se integra en `main` y en `develop`. Así, la corrección del hotfix llega
   también a `develop`.

Si no integras el hotfix en la **release abierta**, esta no tendrá la corrección: probarías la `1.1.0` sin el arreglo y
la corrección no llegaría a `develop` a través de la release.

**¿Y si `develop` necesita la corrección antes?**

Por ejemplo, un developer está trabajando en una feature y ese error no le permite avanzar. En ese caso, no espera a que
termine la release: el hotfix se integra en `main`, en la `release` abierta y además en `develop`. La rama del hotfix se
elimina después de completar esas integraciones.

### 🛠️ Ramas adicionales (convenciones de equipo)

No son tipos del modelo original, pero ayudan cuando todo entra mediante **Pull Requests:**

| Rama       | Sale de     | Se integra a         | Para qué                                                        |
|------------|-------------|----------------------|-----------------------------------------------------------------|
| `bugfix/*` | `release/*` | La misma `release/*` | Error encontrado al probar la release                           |
| `bugfix/*` | `develop`   | `develop`            | Error aún no publicado, fuera de una release                    |
| `chore/*`  | `develop`   | `develop`            | Cambiar la versión o resolver conflictos al traer otros cambios |
| `chore/*`  | `release/*` | La misma `release/*` | Resolver conflictos al llevar un hotfix a la release            |

> ℹ️ El [artículo original de Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/), autor de
> GitFlow, permite corregir errores **directamente** en la `release/*`. Aquí usamos `bugfix/*` para que cada corrección
> pase por un Pull Request y tenga su revisión.

> ℹ️ Una rama `chore/*` es temporal y sirve para tareas de apoyo, no para crear funcionalidades ni corregir errores.
> Por ejemplo, para llevar `release/1.0.0` a `develop` cuando hay conflictos: se crea la `chore/*` desde `develop`, se
> hace merge de `release/1.0.0` dentro de ella, se resuelven los conflictos y se abre un PR hacia `develop`. Se elimina
> después de integrarse.
>
> En general, `chore` se usa para tareas de mantenimiento. En esta guía nos limitamos a esos dos usos para que sea fácil
> de seguir.

---

## 📏 Convenciones del equipo

### 🏷️ Nombres de ramas

En inglés, en minúsculas y con guiones.

| Tipo          | Formato                       | Ejemplo                               |
|---------------|-------------------------------|---------------------------------------|
| Feature       | `feature/<descripcion>`       | `feature/create-product`              |
| Release       | `release/<MAJOR.MINOR.PATCH>` | `release/1.0.0`                       |
| Hotfix        | `hotfix/<MAJOR.MINOR.PATCH>`  | `hotfix/1.0.1`                        |
| Bugfix        | `bugfix/<descripcion>`        | `bugfix/case-insensitive-name-search` |
| Mantenimiento | `chore/<descripcion>`         | `chore/back-merge-release-1.0.0`      |

> 💼 En muchas empresas se agrega el código del ticket: `feature/PROJ-123-create-product`.

### ✍️ Mensajes de commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/), con el formato
`tipo(alcance opcional): descripción`.

| Tipo       | Uso                                          | Ejemplo                                |
|------------|----------------------------------------------|----------------------------------------|
| `feat`     | Funcionalidad nueva                          | `feat: add endpoint to list products`  |
| `fix`      | Corrección de un error                       | `fix: validate product name and price` |
| `chore`    | Mantenimiento                                | `chore(release): set version 1.0.0`    |
| `test`     | Solo pruebas                                 | `test: add product service tests`      |
| `docs`     | Solo documentación                           | `docs: update README`                  |
| `refactor` | Mejora interna sin cambiar el comportamiento | `refactor: simplify product filters`   |

### 🔁 Estrategia de integración

En todos los PR usamos `Create a merge commit`. Equivale a un merge con `--no-ff`: siempre crea un commit de merge,
así que el historial muestra qué commits entraron juntos.

> 💼 **En otras empresas:** muchas usan **Squash and merge** (un commit por feature) o **Rebase and merge** (historial
> lineal). Depende del equipo. En GitFlow conviene el commit de merge, sobre todo en `release/*` y `hotfix/*`: como van
> a dos destinos, un squash crearía commits distintos en cada uno y Git no reconocería que es el mismo trabajo.

---

## 🔢 Versionado y tags

Usamos [versionado semántico](https://semver.org/lang/es/): **`MAJOR.MINOR.PATCH`**.

| Parte     | Sube cuando...                                                        | Ejemplo           |
|-----------|-----------------------------------------------------------------------|-------------------|
| **MAJOR** | Hay cambios **incompatibles**: los clientes de la API deben adaptarse | `1.4.2` → `2.0.0` |
| **MINOR** | Se agrega funcionalidad **compatible**                                | `1.0.2` → `1.1.0` |
| **PATCH** | Se **corrige** un error de forma compatible                           | `1.0.0` → `1.0.1` |

- Cuando sube un número, **los de su derecha vuelven a cero**.
- El número lo decide **el tipo de cambio publicado**, no el nombre de la rama. Una release que solo trae correcciones
  sería PATCH; una con funcionalidades compatibles, MINOR.
- Ejemplo de `2.0.0`: renombrar en el JSON el campo `price` a `unitPrice`. Los clientes que leen `price` dejarían de
  funcionar. El flujo sería el de una release (`release/2.0.0`).

### 📅 Línea de versiones de esta práctica

| Orden | Rama            | Tag      | Motivo                                       |
|-------|-----------------|----------|----------------------------------------------|
| 1     | `release/1.0.0` | `v1.0.0` | Primera versión estable                      |
| 2     | `hotfix/1.0.1`  | `v1.0.1` | Corrección en producción                     |
| 3     | `hotfix/1.0.2`  | `v1.0.2` | Otra corrección, con `release/1.1.0` abierta |
| 4     | `release/1.1.0` | `v1.1.0` | Funcionalidad nueva compatible               |

### ☕ Versión en Maven

| Valor en `pom.xml` | Significado                               |
|--------------------|-------------------------------------------|
| `1.1.0-SNAPSHOT`   | Versión **en desarrollo** (puede cambiar) |
| `1.1.0`            | Versión **final** de una release          |

El **tag** lleva el prefijo `v` (`v1.1.0`); la versión de Maven no (`1.1.0`). Usamos **tags anotados** (`git tag -a`),
que guardan autor, fecha y mensaje.

---

## 👥 Equipo, reglas y recorrido

| Usuario           | Correo                         | Rol                                              | Directorio de trabajo         |
|-------------------|--------------------------------|--------------------------------------------------|-------------------------------|
| `magadiflo`       | magadiflo@gmail.com            | Líder técnico y developer. Dueño del repositorio | `M:\practice\magadiflo`       |
| `dev-partner-lab` | martin.g.diaz.flores@gmail.com | Developer                                        | `M:\practice\dev-partner-lab` |

### ✅ Reglas de revisión

- Todo cambio en `main` y `develop` entra mediante un **Pull Request** (PR).
- **El autor de un PR no puede aprobarlo** en GitHub. Aprueba el otro usuario.
    - PR de `dev-partner-lab` → revisa `magadiflo`.
    - PR de `magadiflo` → revisa `dev-partner-lab`.
- Después de la aprobación, **en esta práctica `magadiflo` hace el merge**. Aprobar y hacer merge son acciones
  distintas.
- No usamos permisos de administrador para saltarnos las reglas.

### 🏷️ Cómo leer esta guía

Antes de cada grupo de pasos verás quién los ejecuta:

- 👑 **`[magadiflo]`**: trabaja en `M:\practice\magadiflo\gitflow-github-practice`.
- 🧑‍💻 **`[dev-partner-lab]`**: trabaja en `M:\practice\dev-partner-lab\gitflow-github-practice`.

> 💡 El usuario `magadiflo` **usará la línea de comando Cmder**, mientras que el usuario `dev-partner-lab` usará el
> **Git Bash**. Para GitHub en la web, **un navegador o perfil distinto por cuenta** (o una ventana privada).
> Así no confundes quién hace cada acción.

> 📦 Cada comando se explica **la primera vez** que aparece. Si luego aparece con una opción nueva, se explica solo esa
> opción. Consulta el [índice de comandos](#comandos).

### 🛣️ Recorrido de la práctica

| PR  | Escenario | Rama origen → destino                                           | Autor           | Aprueba         |
|-----|-----------|-----------------------------------------------------------------|-----------------|-----------------|
| #1  | 1         | `feature/list-products` → `develop`                             | dev-partner-lab | magadiflo       |
| #2  | 2         | `feature/create-product` → `develop`                            | dev-partner-lab | magadiflo       |
| #3  | 3         | `feature/search-products-by-name` → `develop`                   | magadiflo       | dev-partner-lab |
| #4  | 3         | `feature/filter-products-by-max-price` → `develop`              | dev-partner-lab | magadiflo       |
| #5  | 4         | `chore/bump-version-1.1.0-snapshot` → `develop`                 | magadiflo       | dev-partner-lab |
| #6  | 4         | `bugfix/case-insensitive-name-search` → `release/1.0.0`         | dev-partner-lab | magadiflo       |
| #7  | 4         | `release/1.0.0` → `main`                                        | magadiflo       | dev-partner-lab |
| #8  | 4         | `chore/back-merge-release-1.0.0` → `develop`                    | magadiflo       | dev-partner-lab |
| #9  | 5         | `hotfix/1.0.1` → `main`                                         | magadiflo       | dev-partner-lab |
| #10 | 5         | `chore/back-merge-hotfix-1.0.1` → `develop`                     | magadiflo       | dev-partner-lab |
| #11 | 6         | `feature/get-product-by-id` → `develop`                         | dev-partner-lab | magadiflo       |
| #12 | 6         | `chore/bump-version-1.2.0-snapshot` → `develop`                 | magadiflo       | dev-partner-lab |
| #13 | 6         | `hotfix/1.0.2` → `main`                                         | dev-partner-lab | magadiflo       |
| #14 | 6         | `chore/merge-hotfix-1.0.2-into-release-1.1.0` → `release/1.1.0` | dev-partner-lab | magadiflo       |
| #15 | 7         | `release/1.1.0` → `main`                                        | magadiflo       | dev-partner-lab |
| #16 | 7         | `chore/back-merge-release-1.1.0` → `develop`                    | magadiflo       | dev-partner-lab |

> ℹ️ Los números de PR de la tabla (`#1`, `#2`, ...) son referenciales. GitHub los asigna automáticamente con un mismo
> contador para Issues y Pull Requests. Si antes creas un Issue o un PR adicional (aunque luego lo cierres), tus números
> serán distintos. En ese caso, guíate por las ramas de origen y destino.

---

## 🧰 Preparación del entorno

**Necesitas:** Git para Windows (incluye Git Credential Manager), JDK 25, un editor o IDE y las dos cuentas de GitHub.
No necesitas instalar Maven: el proyecto trae **Maven Wrapper**.

### 1️⃣ Verificar herramientas

👑 **`[magadiflo]`**

```bash
$ git --version
$ java -version
$ git credential-manager --version
```

**¿Qué hacen?** Confirman que las herramientas están instaladas.

- `git --version`: muestra la versión de Git.
- `java -version`: muestra la versión de Java que se ejecuta. Debe ser la 25.
- `git credential-manager --version`: muestra la versión de **Git Credential Manager (GCM)**, el programa que guarda y
  entrega tus credenciales de GitHub cuando usas HTTPS.

`git switch` requiere Git 2.23 o superior.

### 2️⃣ Revisar la configuración global y los alias

👑 **`[magadiflo]`**

```bash
C:\cmder
$ git config --global --list
core.editor="C:\Users\magadiflo\AppData\Local\Programs\Microsoft VS Code\bin\code" --wait
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
user.name=Martín Díaz
user.email=magadiflo@gmail.com
alias.lg=log --oneline --decorate --all --graph
alias.s=status -s -b
credential.https://github.com.username=magadiflo
```

**¿Qué hace?** Muestra la configuración que aplica a **todos los repositorios** de tu usuario de Windows.

- `git config`: lee o escribe la configuración de Git.
- `--global`: trabaja con la configuración global (archivo `.gitconfig` de tu usuario).
- `--list`: lista las claves y sus valores.

`magadiflo` **usará esta identidad global**; no hay que cambiar nada.

#### 🔤 Alias de la práctica

**En nuestra PC ya existen.** Estos comandos quedan como referencia para otra computadora:

```bat
git config --global alias.lg "log --oneline --decorate --all --graph"
git config --global alias.s "status -s -b"
```

**¿Qué hacen?** Crean atajos: `git lg` y `git s`. Un **alias** es un nombre corto para un comando; no viene con Git por
defecto.

- `alias.lg "..."`: al escribir `git lg`, Git ejecuta `git log` con estas opciones:
    - `log`: muestra el historial de commits.
    - `--oneline`: un commit por línea, con el hash abreviado y el mensaje.
    - `--decorate`: muestra qué ramas y tags apuntan a cada commit.
    - `--all`: incluye el historial de todas las referencias (ramas locales, remotas y tags), no solo la rama actual.
    - `--graph`: dibuja las bifurcaciones y merges con líneas.
- `alias.s "..."`: al escribir `git s`, Git ejecuta `git status` con estas opciones:
    - `status`: muestra el estado de los archivos.
    - `-s`: formato corto (*short*). Por ejemplo, `??` es un archivo sin seguimiento, `M` modificado, `A` agregado y
      `UU` en conflicto.
    - `-b`: incluye la rama actual y su relación con la rama remota.

> 💡 Los alias son globales y ambos directorios usan la misma cuenta de Windows, así que sirven para los dos usuarios. Si
> `git lg` abre un visor paginado, sal con la tecla `q`.

### 3️⃣ Crear el repositorio en GitHub

👑 **`[magadiflo]`** (en el navegador)

1. **New repository**.
2. **Repository name:** `gitflow-github-practice`.
3. **Visibility:** **Public**. Con GitHub Free, los rulesets están disponibles en repositorios públicos.
4. **No agregues** README, `.gitignore` ni licencia. El repositorio debe quedar **vacío**.
5. **Create repository**.

> ⚠️ Como es público, nunca subas contraseñas, tokens ni datos privados. Los correos de los commits también quedan
> visibles. Si quieres ocultar el tuyo, GitHub ofrece una dirección `noreply` en **Settings → Emails**.

![02.png](assets/current/theory/02.png)

![03.png](assets/current/theory/03.png)

### 4️⃣ Invitar al colaborador

👑 **`[magadiflo]`** (en el navegador)

1. En el repositorio: **Settings → Collaborators → Add people**.
2. Busca `dev-partner-lab` y envía la invitación.

![04.png](assets/current/theory/04.png)

🧑‍💻 **`[dev-partner-lab]`** (en su navegador)

1. Abre la invitación (desde el correo o las notificaciones de GitHub).
2. **Accept invitation**.

![05.png](assets/current/theory/05.png)

Con esto obtiene permiso de escritura: puede subir ramas y sus aprobaciones cuentan para las reglas.

![06.png](assets/current/theory/06.png)

### 5️⃣ Clonar el repositorio (magadiflo)

👑 **`[magadiflo]`**

````bash
C:\cmder
$ mkdir M:\practice\magadiflo\

C:\cmder
$ cd /d M:\practice\magadiflo\

M:\practice\magadiflo
$ git clone https://github.com/magadiflo/gitflow-github-practice.git
Cloning into 'gitflow-github-practice'...
warning: You appear to have cloned an empty repository.

M:\practice\magadiflo
$ cd gitflow-github-practice\

M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ 
````

**¿Qué hacen?** Crean el área de trabajo de `magadiflo`, descargan el repositorio y entran en él.

- `mkdir M:\practice\magadiflo`: crea la carpeta (en Cmder/CMD también crea las carpetas intermedias que falten). La
  unidad `M:` debe existir.
- `cd /d M:\practice\magadiflo`: cambia de carpeta. `/d` permite cambiar también de **unidad** (por ejemplo, de `C:` a
  `M:`).
- `git clone <url>`: copia el repositorio remoto a tu PC, con su historial, y registra el remoto con el nombre
  **`origin`**.
    - `https://`: protocolo usado para comunicarse con GitHub.
    - `github.com/magadiflo/gitflow-github-practice.git`: servidor, **dueño** del repositorio y nombre del repositorio.
- `cd gitflow-github-practice`: entra en la carpeta recién creada.

La advertencia es esperada: el repositorio está vacío.

#### 🪪 Comprobar la identidad

Primero revisamos la configuración **local** del repositorio, para verificar que no tenga una identidad propia:

````bash
M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git config --local --list
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
remote.origin.url=https://github.com/magadiflo/gitflow-github-practice.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
````

- `--local`: trabaja únicamente con la configuración de **este repositorio**, guardada en `.git/config`.
- `--list`: lista las claves y sus valores.

En el resultado no aparecen `user.name`, `user.email` ni `credential.https://github.com.username`.

Ahora revisamos la configuración **global**:

````bash
M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git config --global --list
core.editor="C:\Users\magadiflo\AppData\Local\Programs\Microsoft VS Code\bin\code" --wait
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
user.name=Martín Díaz
user.email=magadiflo@gmail.com
alias.lg=log --oneline --decorate --all --graph
alias.s=status -s -b
credential.https://github.com.username=magadiflo
````

Como el repositorio no define una identidad local, Git usará la global para la **autoría de los commits**:

- `user.name`: nombre que figurará como autor.
- `user.email`: correo del autor. GitHub lo usa para asociar el commit con una cuenta.

Además, en la configuración global tenemos esta entrada:

````bash
credential.https://github.com.username=magadiflo 
````

La establecimos anteriormente, en otro proyecto, con el siguiente comando. Por eso ya aparece aquí y **no es necesario
volver a ejecutarlo**:

````bash
C:\cmder
$ git config --global credential.https://github.com.username "magadiflo"
````

- `credential.https://github.com.username`: indica el nombre de usuario para las credenciales de `https://github.com`.
- `"magadiflo"`: nombre de la cuenta de GitHub que se usará **por defecto** para autenticarse. Si un repositorio no
  indica otra cuenta, ya sea en su configuración local o en la URL remota, **Git Credential Manager (GCM)** usará la
  credencial de `magadiflo`, por ejemplo al hacer `git push`. Si todavía no la tiene guardada, pedirá iniciar sesión.

Al ser una configuración global, se aplica a los repositorios que usen `https://github.com` con nuestro usuario de
Windows. Tienen prioridad sobre ella una configuración local del repositorio o un usuario escrito en la URL remota.

> ℹ️ Esta entrada **no guarda una contraseña ni un token**, y tampoco define el autor de los commits. Solo indica qué
> cuenta usar al autenticarse.

Más adelante, como trabajaremos con otro usuario, en el repositorio de `dev-partner-lab` configuraremos **a nivel
local** tanto su identidad como su cuenta de GitHub.

En resumen:

| Configuración                            | Responde a                                  |
|------------------------------------------|---------------------------------------------|
| `user.name` y `user.email`               | ¿Quién figura como **autor del commit**?    |
| `credential.https://github.com.username` | ¿Con qué **cuenta de GitHub** me autentico? |

### 6️⃣ Crear el proyecto Spring Boot

👑 **`[magadiflo]`**
(en [start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=4.2.0&packaging=jar&configurationFileFormat=yaml&jvmVersion=25&groupId=dev.magadiflo&artifactId=gitflow-github-practice&packageName=dev.magadiflo.gitflow.app&dependencies=web,lombok))

| Campo        | Valor                                      |
|--------------|--------------------------------------------|
| Project      | Maven                                      |
| Language     | Java                                       |
| Spring Boot  | 4.2.0 (o el último parche estable `4.2.x`) |
| Group        | `dev.magadiflo`                            |
| Artifact     | `gitflow-github-practice`                  |
| Name         | `gitflow-github-practice`                  |
| Package name | `dev.magadiflo.gitflow.app`                |
| Packaging    | Jar                                        |
| Java         | 25                                         |
| Dependencies | **Spring Web**, **Lombok**                 |

1. Presiona **Generate** y descarga el ZIP.
2. Extrae **el contenido** de la carpeta del ZIP dentro de `M:\practice\magadiflo\gitflow-github-practice`. El `pom.xml`
   debe quedar en la raíz del repositorio, junto a la carpeta oculta `.git`. Incluye también `.gitignore`,
   `.gitattributes` y `.mvn`.
3. En `pom.xml`, cambia **la versión del proyecto** (la que está debajo de
   `<artifactId>gitflow-github-practice</artifactId>`, **no** la de `<parent>`):
    ```xml
    <version>1.0.0-SNAPSHOT</version>
    ```

> ℹ️ Deja que Initializr genere el `pom.xml`. Incluye el starter web (`spring-boot-starter-webmvc` en Spring Boot 4),
> su starter de pruebas (`spring-boot-starter-webmvc-test`, que trae JUnit y AssertJ), Lombok y la configuración para
> que Lombok procese sus anotaciones. No reemplaces ese archivo.

Comprueba que el proyecto funciona antes del primer commit:

```bash
M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ mvnw clean test
...
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.301 s -- in dev.magadiflo.gitflow.app.GitflowGithubPracticeApplicationTests
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  9.501 s
[INFO] Finished at: 2026-11-27T17:59:19-05:00
[INFO] ------------------------------------------------------------------------
```

**¿Qué hace?** Compila el proyecto desde cero y ejecuta las pruebas.

- `mvnw`: ejecuta **Maven Wrapper** (en Windows, el archivo `mvnw.cmd`). Usa la versión de Maven definida por el
  proyecto y la descarga si todavía no está disponible.
- `clean`: borra la carpeta `target`, donde quedan los archivos de compilaciones anteriores.
- `test`: compila el proyecto y ejecuta sus pruebas.

Al generar el proyecto con Spring Initializr, también se genera esta prueba por defecto:

````java
@SpringBootTest
class GitflowGithubPracticeApplicationTests {

    @Test
    void contextLoads() {
    }

}
````

- `@SpringBootTest`: carga el contexto de la aplicación Spring Boot para la prueba.
- `contextLoads()`: aunque está vacío, la prueba **falla si el contexto de Spring no puede cargarse**, por ejemplo por
  un error de configuración. Si pasa, sabemos que el contexto se cargó correctamente.

> ℹ️ Con la configuración por defecto de `@SpringBootTest`, esta prueba no levanta un servidor web real. La aplicación
> la ejecutaremos más adelante con `mvnw spring-boot:run`.

### 7️⃣ Primer commit y creación de `develop`

👑 **`[magadiflo]`**

````bash
M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git s
## No commits yet on main...origin/main [gone]
?? .gitattributes
?? .gitignore
?? .mvn/
?? mvnw
?? mvnw.cmd
?? pom.xml
?? src/

M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git add .
warning: in the working copy of '.gitattributes', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of '.gitignore', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of '.mvn/wrapper/maven-wrapper.properties', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'mvnw.cmd', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'pom.xml', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/main/java/dev/magadiflo/gitflow/app/GitflowGithubPracticeApplication.java', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/main/resources/application.yml', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'src/test/java/dev/magadiflo/gitflow/app/GitflowGithubPracticeApplicationTests.java', LF will be replaced by CRLF the next time Git touches it

M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git commit -m "chore: initialize Spring Boot project"
[main (root-commit) 7733657] chore: initialize Spring Boot project
 9 files changed, 631 insertions(+)
 create mode 100644 .gitattributes
 create mode 100644 .gitignore
 create mode 100644 .mvn/wrapper/maven-wrapper.properties
 create mode 100644 mvnw
 create mode 100644 mvnw.cmd
 create mode 100644 pom.xml
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/GitflowGithubPracticeApplication.java create mode 100644 src/main/resources/application.yml
 create mode 100644 src/test/java/dev/magadiflo/gitflow/app/GitflowGithubPracticeApplicationTests.java

M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git push -u origin main
Enumerating objects: 27, done.
Counting objects: 100% (27/27), done.
Delta compression using up to 8 threads
Compressing objects: 100% (15/15), done.
Writing objects: 100% (27/27), 9.51 KiB | 1.58 MiB/s, done.
Total 27 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/magadiflo/gitflow-github-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'. 
````

> ℹ️ Estamos en la rama `main`, como muestra la consola. Si tu rama inicial tuviera otro nombre, por ejemplo `master`,
> antes de hacer el push renómbrala con `git branch -M main`. Aquí `branch -M` cambia el nombre de la rama actual;
> la opción `-M` fuerza el cambio, incluso si ya existiera una rama local con el nombre de destino, así que úsala con
> cuidado.

**¿Qué hacen?** Revisan los archivos, guardan el proyecto en un commit y lo suben a GitHub.

- `git s`: nuestro alias de estado. Úsalo **antes de agregar** para saber qué cambios hay en el proyecto y dónde se
  encuentran: en el **working directory** (aún sin preparar) o en el **staging area** (listos para el commit). También
  muestra los archivos nuevos que Git todavía no rastrea. Aprovecha para revisar que no vayas a agregar archivos que no
  quieres subir.
- `git add .`: agrega al **área de preparación** (*staging*) los cambios de la carpeta actual y sus subcarpetas. `.`
  significa "la carpeta actual". Respeta las reglas de `.gitignore` para los archivos que aún no están rastreados.
- `git commit -m "..."`: crea un commit con lo preparado.
    - `-m`: define el mensaje en el mismo comando.
    - `chore:`: es el **tipo** de commit, según la convención que seguimos. **Indica una tarea de mantenimiento o
      configuración.** En este caso, subir la base del proyecto, que todavía no incluye funcionalidades de nuestra API
      ni corrige errores.
    - `initialize Spring Boot project`: es la **descripción** del commit, un resumen breve del cambio (*"inicializa el
      proyecto Spring Boot"*). Por convención, el verbo se escribe en **modo imperativo**: `initialize`, no
      `initialized` ni `initializes`.
- `git push -u origin main`: envía los commits al repositorio remoto.
    - `origin`: nombre del remoto.
    - `main`: rama que se sube.
    - `-u` (`--set-upstream`): vincula la rama local con `origin/main`. Después podrás usar `git push` sin más datos.

> 🔐 En el primer `push`, GCM puede abrir el navegador. **Inicia sesión como `magadiflo`**. Si ya tiene guardada esa
> credencial, no preguntará.

Ahora creamos `develop` desde `main`:

````bash
M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git lg
* 7733657 (HEAD -> main, origin/main) chore: initialize Spring Boot project

M:\practice\magadiflo\gitflow-github-practice (main -> origin)
$ git switch -c develop
Switched to a new branch 'develop'

M:\practice\magadiflo\gitflow-github-practice (develop)
$ git push -u origin develop
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'develop' on GitHub by visiting:
remote:      https://github.com/magadiflo/gitflow-github-practice/pull/new/develop
remote:
To https://github.com/magadiflo/gitflow-github-practice.git
 * [new branch]      develop -> develop
branch 'develop' set up to track 'origin/develop'.

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
* 7733657 (HEAD -> develop, origin/main, origin/develop, main) chore: initialize Spring Boot project 
````

**¿Qué hacen?** Crean `develop`, la suben y muestran el historial.

- `git switch -c develop`: crea una rama **desde donde estás** y te cambia a ella.
    - `switch`: cambia de rama.
    - `-c` (`--create`): crea la rama antes de cambiar. Es la alternativa moderna a `git checkout -b`.
- `git lg`: tu alias para ver el historial gráfico.

`HEAD ->` indica la rama en la que estás. `main` y `develop` son ramas **locales**; las que empiezan con `origin/` son
tu referencia local del estado del **remoto**.

```mermaid
flowchart LR
    A["main"] -->|" git switch -c develop "| B["develop"]
```

*(Todavía no hay un commit nuevo: ambas ramas apuntan al mismo.)*

### 8️⃣ Configurar GitHub

👑 **`[magadiflo]`** (en el navegador)

#### a) Métodos de merge

En **Settings → General → Pull Requests**:

- ✅ **Allow merge commits**
- ⬜ **Allow squash merging**
- ⬜ **Allow rebase merging**
- ⬜ **Automatically delete head branches** (déjalo desactivado)

![07.png](assets/current/theory/07.png)

> ⚠️ Las ramas `release/*` y `hotfix/*` necesitan **dos integraciones**. Con la eliminación automática activada, GitHub
> puede borrarlas después de la primera. Las eliminaremos manualmente.

#### b) Proteger `main` y `develop`

En **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

| Opción                                                             | Valor                                                                    |
|--------------------------------------------------------------------|--------------------------------------------------------------------------|
| Ruleset name                                                       | `protect-main-and-develop`                                               |
| Enforcement status                                                 | **Active**                                                               |
| Bypass list                                                        | Vacía                                                                    |
| Target branches                                                    | **Include default branch** (`main`) y **Include by pattern** → `develop` |
| Restrict deletions                                                 | ✅                                                                       |
| Block force pushes                                                 | ✅                                                                       |
| Require a pull request before merging                              | ✅                                                                       |
| ↳ Required approvals                                               | `1`                                                                      |
| ↳ Dismiss stale pull request approvals when new commits are pushed | ✅                                                                       |
| ↳ Require conversation resolution before merging                   | ✅                                                                       |
| ↳ Allowed merge methods                                            | Solo **Merge**                                                           |

- **Require a pull request:** impide el push directo.
- **Required approvals:** exige la aprobación de otra persona con permiso de escritura.
- **Dismiss stale approvals:** si entran cambios nuevos al PR, la aprobación anterior deja de valer.
- **Conversation resolution:** no se puede hacer merge con comentarios de revisión sin resolver.
- **Bypass list vacía:** las reglas se aplican también al dueño.

Guarda con **Create**.

> 💼 En una empresa también es común exigir que pase la **integración continua** (CI) antes del merge, usar un archivo
> `CODEOWNERS` para asignar revisores y proteger los tags y las ramas `release/*`. Para mantener el foco en GitFlow,
> aquí no los configuramos; en las releases respetamos las reglas por acuerdo del equipo.

![08.png](assets/current/theory/08.png)

### 9️⃣ Clonar y configurar a `dev-partner-lab`

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 ~
$ cd M:

magadiflo@SysEngJava UCRT64 /m
$ mkdir M:/practice/dev-partner-lab

magadiflo@SysEngJava UCRT64 /m
$ cd practice/dev-partner-lab/

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab
$ git clone https://github.com/magadiflo/gitflow-github-practice.git
Cloning into 'gitflow-github-practice'...
remote: Enumerating objects: 27, done.
remote: Counting objects: 100% (27/27), done.
remote: Compressing objects: 100% (15/15), done.
remote: Total 27 (delta 0), reused 27 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (27/27), done.

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab
$ cd gitflow-github-practice/

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git lg
* 7733657 (HEAD -> main, origin/main, origin/develop, origin/HEAD) chore: initialize Spring Boot project
````

> ℹ️ **¿Qué es `origin/HEAD`?** Es una referencia local que indica cuál es la **rama predeterminada** del remoto
> `origin`; en nuestro caso, `origin/main`. No es una rama de trabajo.
>
> - En el clon de `dev-partner-lab` aparece porque, al clonar, el repositorio remoto **ya tenía commits** y Git
>   creó esa referencia.
> - En el clon de `magadiflo` todavía no aparece porque lo clonamos cuando el repositorio **estaba vacío**.
>
> En versiones recientes de Git, un `git fetch origin` posterior puede crearla automáticamente. Si no aparece y se
> necesita, podemos crearla con `git remote set-head origin --auto`.

- `git remote set-head origin --auto`: consulta cuál es la rama predeterminada en `origin` y actualiza `origin/HEAD`
  en tu clon. No cambia nada en GitHub.

> 💡 **En conclusión:** en esta práctica no necesitamos hacer nada con `origin/HEAD`; **podemos ignorarlo**. Puede
> servir como atajo hacia la rama predeterminada (por ejemplo, `git log origin`), pero aquí usaremos nombres
> explícitos como `origin/main` u `origin/develop`.

Configura la identidad **antes de hacer cualquier commit**:

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config --local user.name "dev-partner-lab"

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config --local user.email "martin.g.diaz.flores@gmail.com"

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config --local --list
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
remote.origin.url=https://github.com/magadiflo/gitflow-github-practice.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
user.name=dev-partner-lab
user.email=martin.g.diaz.flores@gmail.com
````

**¿Qué hacen?** Definen la autoría solo para este clon y muestran su configuración local para comprobarla.

- `--local`: guarda el valor en `.git/config` de **este repositorio**. La configuración local **tiene prioridad** sobre
  la global.

Comprueba el valor efectivo y el remoto:

```bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config user.name
dev-partner-lab

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config user.email
martin.g.diaz.flores@gmail.com

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git remote -v
origin  https://github.com/magadiflo/gitflow-github-practice.git (fetch)
origin  https://github.com/magadiflo/gitflow-github-practice.git (push)
```

**¿Qué hace `git remote -v`?** Lista los repositorios remotos configurados.

- `remote`: administra los remotos.
- `-v` (*verbose*): muestra también las URL para descargar (*fetch*) y subir (*push*).

> ℹ️ Dentro de un repositorio, `git config user.name` muestra el **valor efectivo**: si existe una configuración local,
> normalmente prevalece; si no, Git usa la de un nivel más general, como la global. En cambio,
> `git config --local user.name` consulta **solo la configuración local**. Lo mismo aplica para `user.email`.

> 💡 GitHub usa el **correo del commit** para saber a qué cuenta pertenece. Por eso, el correo configurado en
> `user.email` debe estar agregado y verificado en la cuenta `dev-partner-lab` de GitHub (**Settings → Emails**).
> Así, GitHub mostrará sus commits asociados a ese usuario.

Después de configurar la identidad en el **repositorio local** de `dev-partner-lab`, también debemos indicar con qué
cuenta de GitHub se autenticará. Esto es **muy importante**: sin esta configuración, el clon heredaría `magadiflo` de
nuestra configuración global para autenticarse, aunque los commits salieran a nombre de `dev-partner-lab`.
Configúralo **antes del primer push**:

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config --local credential.https://github.com.username "dev-partner-lab"

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config --local --list
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
remote.origin.url=https://github.com/magadiflo/gitflow-github-practice.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
user.name=dev-partner-lab
user.email=martin.g.diaz.flores@gmail.com
credential.https://github.com.username=dev-partner-lab
````

**¿Qué hacen?** Definen la cuenta de GitHub con la que se autenticará este **repositorio local** y muestran su
configuración local para comprobarla.

- `--local credential.https://github.com.username "dev-partner-lab"`: indica que, en **este repositorio**, la cuenta
  para autenticarse en GitHub es `dev-partner-lab`. Tiene prioridad sobre el valor global (`magadiflo`).

#### 🔐 Autoría y autenticación no son lo mismo

| Concepto          | Lo define                                                                                    | Responde a                           |
|-------------------|----------------------------------------------------------------------------------------------|--------------------------------------|
| **Autoría**       | `user.name` y `user.email`                                                                   | ¿Quién figura como autor del commit? |
| **Autenticación** | La credencial usada por HTTPS (gestionada por GCM). `credential...username` indica la cuenta | ¿Con qué cuenta se hace el `push`?   |

En nuestro caso, **GCM ya tiene guardadas las dos cuentas de GitHub**, porque las usamos en prácticas anteriores. Para
verlas, ejecutamos:

````bash
C:\cmder
$ git credential-manager github list
magadiflo
dev-partner-lab
````

**¿Qué hace?** Lista las cuentas de GitHub que tienen credenciales almacenadas en GCM.

- `github`: usa los comandos específicos para GitHub.
- `list`: muestra las cuentas guardadas.

ℹ️ Para consultar la cuenta configurada, ejecuta `git config credential.https://github.com.username` dentro del
repositorio.

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git config credential.https://github.com.username
dev-partner-lab
````

👑 **`[magadiflo]`**

````bash
M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git config credential.https://github.com.username
magadiflo
````

> ℹ️ En el clon de `dev-partner-lab`, el valor viene de su configuración **local**. En el de `magadiflo`, como no
> definimos una local, viene de la configuración **global**.

Como ya está guardada la credencial de `dev-partner-lab`, en su primer `push` **GCM puede usarla sin pedir que
iniciemos sesión**.

Si es la primera vez que usas la cuenta en tu PC, o GCM necesita autenticarla nuevamente, te pedirá iniciar sesión.
**Cuidado:** el navegador puede tener abierta la sesión de `magadiflo`. Autoriza desde un perfil o una ventana con la
sesión de `dev-partner-lab` (si el diálogo ofrece un código de dispositivo, puedes ingresarlo en esa ventana).

📖 **Referencia:** si necesitas iniciar sesión por primera vez, consulta
[Primer push de dev-partner-lab: iniciar sesión con la cuenta correcta](https://github.com/magadiflo/trunk-based-development-github/blob/main/README.md#cambio-2-conflicto-en-un-push-directo-magadiflo-y-dev-partner-lab),
donde documentamos ese proceso en otra práctica.

> ✅ **Comprobación recomendada:** después del primer push de `dev-partner-lab`, abre en GitHub la vista **Activity**
> del repositorio y verifica que el push figure a su nombre.

---

## 🚀 Escenario 1: primera feature

**Historia:** el equipo necesita un endpoint que **liste productos**. Lo desarrolla `dev-partner-lab`.

| Rama                    | Sale de   | Se integra a |
|-------------------------|-----------|--------------|
| `feature/list-products` | `develop` | `develop`    |

```mermaid
gitGraph
    commit id: "initialize project"
    branch develop
    commit id: "inicio de develop"
    branch "feature/list-products"
    commit id: "feat: list products"
    checkout develop
    merge "feature/list-products" id: "PR #1"
```

*(El punto `inicio de develop` es solo ilustrativo, para que se vea de qué rama sale la feature.)*

### 1️⃣ Actualizar `develop` y crear la rama

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git lg
* 7733657 (HEAD -> main, origin/main, origin/develop, origin/HEAD) chore: initialize Spring Boot project

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (main)
$ git switch develop
branch 'develop' set up to track 'origin/develop'.
Switched to a new branch 'develop'

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git lg
* 7733657 (HEAD -> develop, origin/main, origin/develop, origin/HEAD, main) chore: initialize Spring Boot project

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git pull origin develop
From https://github.com/magadiflo/gitflow-github-practice
 * branch            develop    -> FETCH_HEAD
Already up to date.

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git switch -c feature/list-products
Switched to a new branch 'feature/list-products'

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git lg
* 7733657 (HEAD -> feature/list-products, origin/main, origin/develop, origin/HEAD, main, develop) chore: initialize Spring Boot project
````

**¿Qué hacen?** Parten de la versión más reciente de `develop` y crean la rama de trabajo `feature/list-products`.

- `git switch develop`: cambia a `develop`. La primera vez en este clon, **Git crea la rama local a partir de
  `origin/develop` y las vincula.**
- `git pull origin develop`: trae los cambios de `develop` del remoto y los integra en la rama actual.
    - `pull`: descarga (*fetch*) e integra.
    - `origin develop`: remoto y rama de donde se traen los cambios.
- `git switch -c feature/list-products`: crea la rama desde la rama actual (`develop`) y cambia a ella.

> 🔑 **Regla de oro:** **antes** de crear una rama nueva, cámbiate a su rama de origen y actualízala con `git pull`.

#### 🤔 ¿Y `git pull --ff-only origin develop`?

En algunos equipos se actualizan las ramas compartidas así:

````bash
git pull --ff-only origin develop
````

Con `--ff-only`, Git solo permite actualizar la rama si puede **avanzarla** (*fast-forward*). Si tu rama local y la
remota tienen cada una commits que la otra no tiene, se detiene con un error y no las integra. Es una **protección
recomendable** ante un commit hecho por error, pero no es obligatoria en GitFlow.

**En esta guía no la usamos.** Partimos de una regla de trabajo: **no hacemos commits en nuestras ramas locales `main`
ni `develop`**. Trabajamos en otras ramas y los cambios llegan a `main` y `develop` mediante *Pull Requests*. Por eso,
para mantener los comandos sencillos, usamos `git pull origin <rama>`.

> ⚠️ La protección de GitHub impide el push directo, pero **no impide hacer un commit en tu PC**. Antes de crear una
> rama, revisa con `git s`: si muestra `ahead`, tu rama tiene commits que no están en la rama remota de referencia.

### 2️⃣ Implementar la funcionalidad

La estructura del código será:

```text
src/main/java/dev/magadiflo/gitflow/app
├── controller/ProductController.java
├── dto/ProductRequest.java          (escenario 2)
├── model/Product.java
├── service/ProductService.java
└── GitflowGithubPracticeApplication.java   (generada por Initializr)
```

📄 `src/main/java/dev/magadiflo/gitflow/app/model/Product.java`

```java
public record Product(Long id,
                      String name,
                      BigDecimal price) {
}
```

📄 `src/main/java/dev/magadiflo/gitflow/app/service/ProductService.java`

```java
@Service
public class ProductService {

    private final Map<Long, Product> products = new ConcurrentSkipListMap<>();

    public ProductService() {
        this.save(1L, "Laptop", "3500.00");
        this.save(2L, "Mouse", "80.00");
        this.save(3L, "Keyboard", "150.00");
    }

    public List<Product> findAll() {
        return List.copyOf(this.products.values());
    }

    private void save(Long id, String name, String price) {
        this.products.put(id, new Product(id, name, new BigDecimal(price)));
    }
}
```

📄 `src/main/java/dev/magadiflo/gitflow/app/controller/ProductController.java`

```java
@RequiredArgsConstructor
@RestController
@RequestMapping(path = "/api/{version}/products", version = "1")
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public ResponseEntity<List<Product>> findAll() {
        return ResponseEntity.ok(this.productService.findAll());
    }
}
```

`@RequiredArgsConstructor` (Lombok) genera el constructor para inyectar `ProductService`.

📄 `src/main/resources/application.yml`

````yml
spring:
  application:
    name: gitflow-github-practice
  # API Versioning (Spring Boot 4). Ver información en user-service
  mvc:
    api-version:
      required: true
      supported: 1,2
      use:
        path-segment: 1
````

📄 `src/test/java/dev/magadiflo/gitflow/app/service/ProductServiceTest.java`

```java
package dev.magadiflo.gitflow.app.service;

import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

class ProductServiceTest {

    private final ProductService productService = new ProductService();

    @Test
    void shouldListInitialProducts() {
        assertThat(this.productService.findAll()).hasSize(3);
    }
}
```

### 3️⃣ Probar

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ ./mvnw clean test
...
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.178 s -- in dev.magadiflo.gitflow.app.GitflowGithubPracticeApplicationTests
[INFO] Running dev.magadiflo.gitflow.app.service.ProductServiceTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.075 s -- in dev.magadiflo.gitflow.app.service.ProductServiceTest
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  7.084 s
[INFO] Finished at: 2026-11-30T16:31:17-05:00
[INFO] ------------------------------------------------------------------------
````

> 💡 También puedes usar `./mvnw test`, que ejecuta los tests sin borrar antes la carpeta `target/`. En esta guía
> usamos `./mvnw clean test` para partir sin archivos compilados anteriores, algo útil al cambiar de rama o después
> de resolver conflictos.

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ ./mvnw spring-boot:run
...
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.2.0)

2026-11-30T16:33:17.027-05:00  INFO 2344 --- [gitflow-github-practice] [           main] d.m.g.a.GitflowGithubPracticeApplication : Starting GitflowGithubPracticeApplication using Java 25.0.2 with PID 2344 (M:\practice\dev-partner-lab\gitflow-github-practice\target\classes started by magadiflo in M:\practice\dev-partner-lab\gitflow-github-practice)
2026-11-30T16:33:17.034-05:00  INFO 2344 --- [gitflow-github-practice] [           main] d.m.g.a.GitflowGithubPracticeApplication : No active profile set, falling back to 1 default profile: "default"
2026-11-30T16:33:17.641-05:00  INFO 2344 --- [gitflow-github-practice] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 8080 (http)
2026-11-30T16:33:17.652-05:00  INFO 2344 --- [gitflow-github-practice] [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-11-30T16:33:17.652-05:00  INFO 2344 --- [gitflow-github-practice] [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0.27]
2026-11-30T16:33:17.689-05:00  INFO 2344 --- [gitflow-github-practice] [           main] b.w.c.s.WebApplicationContextInitializer : Root WebApplicationContext: initialization completed in 611 ms
2026-11-30T16:33:17.945-05:00  INFO 2344 --- [gitflow-github-practice] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
2026-11-30T16:33:17.949-05:00  INFO 2344 --- [gitflow-github-practice] [           main] d.m.g.a.GitflowGithubPracticeApplication : Started GitflowGithubPracticeApplication in 1.254 seconds (process running for 1.526) 
````

**¿Qué hace `./mvnw spring-boot:run`?** Compila y levanta la aplicación, por defecto en el puerto `8080`. La consola
queda ocupada.

- `spring-boot:run`: ejecuta el objetivo `run` del plugin de Spring Boot.

Abre **otra pestaña** de Cmder:

````bash
$ curl -v http://localhost:8080/api/v1/products | jq
>
< HTTP/1.1 200
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Mon, 30 Nov 2026 21:35:10 GMT
<
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 3500.00
  },
  {
    "id": 2,
    "name": "Mouse",
    "price": 80.00
  },
  {
    "id": 3,
    "name": "Keyboard",
    "price": 150.00
  }
] 
````

**¿Qué hace?** Envía una petición `GET` a la API, muestra el detalle de la comunicación y presenta el JSON de forma
legible.

- `curl`: cliente de línea de comandos para hacer peticiones HTTP.
- `-v` (*verbose*, modo detallado): muestra información de la conexión, la petición enviada y la respuesta recibida.
- `|` (*pipe*): pasa la salida del comando de la izquierda como entrada al comando de la derecha.
- `jq`: herramienta para procesar JSON. Usada sin más argumentos, lo muestra indentado y, en la terminal, con colores.
  No viene incluida con `curl`, así que debe estar instalada.

> 📝 El detalle de `-v` no pasa por el `|`, porque `curl` lo envía por la salida de errores (*stderr*), aunque no haya
> ningún error. A `jq` solo le llega el cuerpo de la respuesta, es decir, el JSON.
>
> En la salida de ejemplo se muestra solo un fragmento: lo más importante es el estado `200`, las cabeceras de la
> respuesta y el JSON.

Detén la aplicación con **Ctrl + C**.

> 💡 Los datos viven en memoria: al reiniciar la aplicación vuelven a los tres productos iniciales.

### 4️⃣ Commit y push

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git s
## feature/list-products
 M src/main/resources/application.yml
?? src/main/java/dev/magadiflo/gitflow/app/controller/
?? src/main/java/dev/magadiflo/gitflow/app/model/
?? src/main/java/dev/magadiflo/gitflow/app/service/
?? src/test/java/dev/magadiflo/gitflow/app/service/

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git diff
diff --git a/src/main/resources/application.yml b/src/main/resources/application.yml
index 2db6990..270d305 100644
--- a/src/main/resources/application.yml
+++ b/src/main/resources/application.yml
@@ -1,3 +1,10 @@
 spring:
   application:
     name: gitflow-github-practice
+  # API Versioning (Spring Boot 4). Ver información en user-service
+  mvc:
+    api-version:
+      required: true
+      supported: 1,2
+      use:
+        path-segment: 1

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git add .

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git commit -m "feat: add endpoint to list products"
[feature/list-products 058a6d9] feat: add endpoint to list products
 5 files changed, 83 insertions(+)
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/controller/ProductController.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/model/Product.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/service/ProductService.java
 create mode 100644 src/test/java/dev/magadiflo/gitflow/app/service/ProductServiceTest.java

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git push -u origin feature/list-products
Enumerating objects: 38, done.
Counting objects: 100% (38/38), done.
Delta compression using up to 8 threads
Compressing objects: 100% (13/13), done.
Writing objects: 100% (25/25), 2.52 KiB | 645.00 KiB/s, done.
Total 25 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'feature/list-products' on GitHub by visiting:
remote:      https://github.com/magadiflo/gitflow-github-practice/pull/new/feature/list-products
remote:
To https://github.com/magadiflo/gitflow-github-practice.git
 * [new branch]      feature/list-products -> feature/list-products
branch 'feature/list-products' set up to track 'origin/feature/list-products'.

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git lg
* 058a6d9 (HEAD -> feature/list-products, origin/feature/list-products) feat: add endpoint to list products
* 7733657 (origin/main, origin/develop, origin/HEAD, main, develop) chore: initialize Spring Boot project
````

**¿Qué hace `git diff`?** Muestra, línea por línea, los cambios en archivos **ya rastreados** que aún no están en
*staging*. Los archivos nuevos no aparecen aquí; los ves con `git s`.

### 5️⃣ Crear el Pull Request

🧑‍💻 **`[dev-partner-lab]`** (en el navegador)

1. **Pull requests → New pull request**.
2. **base:** `develop` ← **compare:** `feature/list-products`.
3. En **Reviewers**, selecciona `magadiflo`.
4. **Create pull request** con un título y una descripción claros.

> ⚠️ GitHub propone `main` como base por defecto. **Revisa siempre la base** antes de crear el PR.

**Título:** `feat: add endpoint to list products`

**Descripción** (plantilla que usaremos):

```markdown
## ¿Qué cambia?

Agrega el endpoint GET /api/v1/products con datos en memoria.

## ¿Cómo probarlo?

1. Ejecutar mvnw.cmd clean test
2. Levantar la aplicación y consultar GET /api/v1/products

## Checklist

- [x] Compila y las pruebas pasan
- [x] La rama base es la correcta
```

![01.png](assets/current/scenery-01/01.png)

![02.png](assets/current/scenery-01/02.png)

### 6️⃣ Revisar y aprobar

👑 **`[magadiflo]`** (en el navegador)

1. Abre el PR `feat: add endpoint to list products`

![03.png](assets/current/scenery-01/03.png)

2. Revisa la pestaña **Commits**.

![04.png](assets/current/scenery-01/04.png)

3. Revisa la pestaña **Files changed**.

![05.png](assets/current/scenery-01/05.png)

4. Prueba la rama en su PC:

👑 **`[magadiflo]`**

````bash
M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
* 7733657 (HEAD -> develop, origin/main, origin/develop, main) chore: initialize Spring Boot project

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git fetch origin
remote: Enumerating objects: 38, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 25 (delta 1), reused 25 (delta 1), pack-reused 0 (from 0)
Unpacking objects: 100% (25/25), 2.50 KiB | 53.00 KiB/s, done.
From https://github.com/magadiflo/gitflow-github-practice
 * [new branch]      feature/list-products -> origin/feature/list-products

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
* 058a6d9 (origin/feature/list-products) feat: add endpoint to list products
* 7733657 (HEAD -> develop, origin/main, origin/develop, origin/HEAD, main) chore: initialize Spring Boot project

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git switch feature/list-products
branch 'feature/list-products' set up to track 'origin/feature/list-products'.
Switched to a new branch 'feature/list-products' 

M:\practice\magadiflo\gitflow-github-practice (feature/list-products -> origin)
$ git lg
* 058a6d9 (HEAD -> feature/list-products, origin/feature/list-products) feat: add endpoint to list products
* 7733657 (origin/main, origin/develop, origin/HEAD, main, develop) chore: initialize Spring Boot project
````

````bash
M:\practice\magadiflo\gitflow-github-practice (feature/list-products -> origin)
$ mvnw clean test
...
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.203 s -- in dev.magadiflo.gitflow.app.GitflowGithubPracticeApplicationTests
[INFO] Running dev.magadiflo.gitflow.app.service.ProductServiceTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.075 s -- in dev.magadiflo.gitflow.app.service.ProductServiceTest
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  7.240 s
[INFO] Finished at: 2026-11-30T17:39:02-05:00
[INFO] ------------------------------------------------------------------------
````

````bash
M:\practice\magadiflo\gitflow-github-practice (feature/list-products -> origin)
$ git switch develop
Switched to branch 'develop'
Your branch is up to date with 'origin/develop'.

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
* 058a6d9 (origin/feature/list-products, feature/list-products) feat: add endpoint to list products
* 7733657 (HEAD -> develop, origin/main, origin/develop, origin/HEAD, main) chore: initialize Spring Boot project
````

**¿Qué hace `git fetch origin`?** Descarga las novedades del remoto (commits y ramas) y actualiza las referencias
`origin/*`, **sin modificar tus ramas locales ni tus archivos**.

Al ejecutar `git switch feature/list-products`, como la rama solo existe en `origin`, Git crea una rama local
vinculada a ella.

3. En **Files changed → Submit review**, escribe un comentario, marca **Approve** y envía la revisión.

![06.png](assets/current/scenery-01/06.png)

### 7️⃣ Hacer el merge y eliminar la rama

👑 **`[magadiflo]`** (en el navegador)

1. En **Conversation**: **Merge pull request → Confirm merge** (debe decir *merge commit*).

![07.png](assets/current/scenery-01/07.png)

![08.png](assets/current/scenery-01/08.png)

2. Presiona **Delete branch**. Esto elimina la rama **del remoto**.

![09.png](assets/current/scenery-01/09.png)

![10.png](assets/current/scenery-01/10.png)

### 8️⃣ Actualizar y limpiar los repositorios locales

🧑‍💻 **`[dev-partner-lab]`**

````bash
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (feature/list-products)
$ git switch develop
Switched to branch 'develop'
Your branch is up to date with 'origin/develop'.

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git lg
* 058a6d9 (origin/feature/list-products, feature/list-products) feat: add endpoint to list products
* 7733657 (HEAD -> develop, origin/main, origin/develop, origin/HEAD, main) chore: initialize Spring Boot project

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git pull origin develop
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 928 bytes | 154.00 KiB/s, done.
From https://github.com/magadiflo/gitflow-github-practice
 * branch            develop    -> FETCH_HEAD
   7733657..8098c87  develop    -> origin/develop
Updating 7733657..8098c87
Fast-forward
 .../gitflow/app/controller/ProductController.java  | 24 ++++++++++++++++++
 .../dev/magadiflo/gitflow/app/model/Product.java   |  8 ++++++
 .../gitflow/app/service/ProductService.java        | 29 ++++++++++++++++++++++
 src/main/resources/application.yml                 |  7 ++++++
 .../gitflow/app/service/ProductServiceTest.java    | 15 +++++++++++
 5 files changed, 83 insertions(+)
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/controller/ProductController.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/model/Product.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/service/ProductService.java
 create mode 100644 src/test/java/dev/magadiflo/gitflow/app/service/ProductServiceTest.java
 
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git lg
*   8098c87 (HEAD -> develop, origin/develop) Merge pull request #1 from magadiflo/feature/list-products
|\
| * 058a6d9 (origin/feature/list-products, feature/list-products) feat: add endpoint to list products
|/
* 7733657 (origin/main, origin/HEAD, main) chore: initialize Spring Boot project

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git fetch --prune origin
From https://github.com/magadiflo/gitflow-github-practice
 - [deleted]         (none)     -> origin/feature/list-products

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git branch -d feature/list-products
Deleted branch feature/list-products (was 058a6d9).

magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git branch -a
* develop
  main
  remotes/origin/HEAD -> origin/main
  remotes/origin/develop
  remotes/origin/main
  
magadiflo@SysEngJava UCRT64 /m/practice/dev-partner-lab/gitflow-github-practice (develop)
$ git lg
*   8098c87 (HEAD -> develop, origin/develop) Merge pull request #1 from magadiflo/feature/list-products
|\
| * 058a6d9 feat: add endpoint to list products
|/
* 7733657 (origin/main, origin/HEAD, main) chore: initialize Spring Boot project
````

**¿Qué hacen?**

- `git fetch --prune origin`: actualiza las referencias y, con `--prune`, **quita** las referencias `origin/*` de ramas
  que ya no existen en GitHub. No borra ramas locales.
- `git branch -d feature/list-products`: elimina la rama **local**.
    - `-d`: borrado **seguro**. Git lo rechaza si detecta commits sin integrar. No uses `-D` (forzado) para saltarte
      esa protección.
- `git branch -a`: lista ramas locales y referencias remotas.
    - `-a` (*all*): todas.

👑 **`[magadiflo]`** (también limpia la copia que usó para probar)

````bash
M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
* 058a6d9 (origin/feature/list-products, feature/list-products) feat: add endpoint to list products
* 7733657 (HEAD -> develop, origin/main, origin/develop, origin/HEAD, main) chore: initialize Spring Boot project

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git pull origin develop
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 928 bytes | 154.00 KiB/s, done.
From https://github.com/magadiflo/gitflow-github-practice
 * branch            develop    -> FETCH_HEAD
   7733657..8098c87  develop    -> origin/develop
Updating 7733657..8098c87
Fast-forward
 src/main/java/dev/magadiflo/gitflow/app/controller/ProductController.java | 24 ++++++++++++++++++++++++
 src/main/java/dev/magadiflo/gitflow/app/model/Product.java                |  8 ++++++++
 src/main/java/dev/magadiflo/gitflow/app/service/ProductService.java       | 29 +++++++++++++++++++++++++++++
 src/main/resources/application.yml                                        |  7 +++++++
 src/test/java/dev/magadiflo/gitflow/app/service/ProductServiceTest.java   | 15 +++++++++++++++
 5 files changed, 83 insertions(+)
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/controller/ProductController.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/model/Product.java
 create mode 100644 src/main/java/dev/magadiflo/gitflow/app/service/ProductService.java
 create mode 100644 src/test/java/dev/magadiflo/gitflow/app/service/ProductServiceTest.java
 
M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
*   8098c87 (HEAD -> develop, origin/develop) Merge pull request #1 from magadiflo/feature/list-products
|\
| * 058a6d9 (origin/feature/list-products, feature/list-products) feat: add endpoint to list products
|/
* 7733657 (origin/main, origin/HEAD, main) chore: initialize Spring Boot project

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git fetch --prune origin
From https://github.com/magadiflo/gitflow-github-practice
 - [deleted]         (none)     -> origin/feature/list-products

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git branch -d feature/list-products
Deleted branch feature/list-products (was 058a6d9).

M:\practice\magadiflo\gitflow-github-practice (develop -> origin)
$ git lg
*   8098c87 (HEAD -> develop, origin/develop) Merge pull request #1 from magadiflo/feature/list-products
|\
| * 058a6d9 feat: add endpoint to list products
|/
* 7733657 (origin/main, origin/HEAD, main) chore: initialize Spring Boot project
````

> ✅ **Ciclo de una feature:** actualizar `develop` → crear rama → desarrollar y probar → commit → push → PR →
> revisión → merge → eliminar rama → actualizar local.

[⬆️ Volver al índice](#indice)

---


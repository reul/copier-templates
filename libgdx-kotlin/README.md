# libgdx-kotlin

[Copier](https://copier.readthedocs.io/) template for a libGDX + Kotlin game project: core + lwjgl3 desktop modules, Gradle Kotlin DSL with a version catalog. Desktop target only — no Android, iOS, or web (GWT/TeaVM) modules.

Stack (kept current, verified to work together):

- libGDX 1.14.2
- Kotlin 2.3.20
- Gradle 9.6.0 (wrapper bootstrapped on generate if `gradle` is on PATH)
- JDK 17 toolchain

## Default dependencies

Declared in `gradle/libs.versions.toml`:

| Library | Module | Version |
| --- | --- | --- |
| libGDX core | `com.badlogicgames.gdx:gdx` | 1.14.2 |
| libGDX LWJGL3 backend | `com.badlogicgames.gdx:gdx-backend-lwjgl3` | 1.14.2 |
| libGDX desktop natives | `com.badlogicgames.gdx:gdx-platform` (classifier `natives-desktop`) | 1.14.2 |
| Fleks (ECS) | `io.github.quillraven.fleks:Fleks` | 2.14 |

Plus the Kotlin JVM Gradle plugin (`org.jetbrains.kotlin.jvm`), version 2.3.20, applied to the `core` and `lwjgl3` modules.

`gradle.properties` is tuned for build speed on a modern machine: assumes 24GB+ RAM and at least 4 cores / 8 threads (8G Gradle daemon heap, 4G Kotlin daemon heap, parallel GC, configuration cache, 8 max workers).

## Usage

[Copier](https://copier.readthedocs.io/) is a Python CLI that copies a template directory tree into a new project, asking you questions (game name, package name, etc.) along the way.

### What is a virtual environment, and why does this need one?

Copier is a Python package, and Python tooling convention is to install packages into an isolated "virtual environment" (a self-contained folder with its own Python and package set) rather than into your system Python, to avoid version conflicts between unrelated projects. You don't need to know the history of `venv`/`virtualenv`/`pipx` to follow this — just use the steps below.

### Recommended: `uv`

[uv](https://docs.astral.sh/uv/) is the current standard tool for this in the Python ecosystem — a single fast binary that replaces `pip`, `venv`, `pipx`, etc. Install it once, system-wide:

```
curl -LsSf https://astral.sh/uv/install.sh | sh   # macOS/Linux
# or: powershell -c "irm https://astral.sh/uv/install.ps1 | iex"   # Windows
```

Then run Copier without installing anything permanently — `uvx` creates a disposable virtual environment behind the scenes just for this command:

```
uvx copier copy gh:<your-account>/libgdx-kotlin my-game
```

(For a local path instead of a Git remote, point `uvx copier copy` at this directory directly, e.g. `uvx copier copy /path/to/libgdx-kotlin my-game`.)

To pull in template updates later (e.g. a bumped libGDX or Kotlin version) onto a project you already generated, run from inside that project:

```
uvx copier update
```

### Alternative: manual venv + pip

If you'd rather not install `uv`, the stdlib way still works:

```
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install copier
copier copy gh:<your-account>/libgdx-kotlin my-game
```

`.venv` is just a local folder holding the isolated install — delete it any time to remove Copier again. Remember to `source .venv/bin/activate` again in any new terminal session before running `copier`.

### After generating

You'll be prompted for a game name, base package, and author. Run the result with `./gradlew lwjgl3:run`.

## Notes

- No KTX (Kotlin extensions for libGDX) is included by default — its latest release officially targets libGDX 1.13.1, one minor behind the libGDX version used here. Add it yourself if you don't mind the slight version lag.
- Desktop (lwjgl3) only — no Android, iOS/RoboVM, or web (GWT/TeaVM) modules. Android in particular is left out to avoid pinning to a specific Android Gradle Plugin version; add platform modules yourself if you need them.
- [Fleks](https://github.com/Quillraven/Fleks) is wired into the `core` module's dependencies but the starter game class doesn't use it yet — it's a Kotlin-native (not Java-ported) ECS, actively maintained, and a better fit for this stack than libGDX's older Ashley extension. See the [Fleks wiki](https://github.com/Quillraven/Fleks/wiki) for `configureWorld { }` usage.

# AGENTS.md

## Overview

RebarMobs is a Minecraft Paper plugin (addon) built on the Rebar framework with Kotlin DSL extensions from GuizhanLib-KT.

## Stack

- **Language**: Kotlin, minimal Java for Paper PluginLoader
- **JDK**: 25 required (CI runs Temurin 25)
- **Build**: Gradle Kotlin DSL + Shadow; `shadowJar` is wired into `build` (classifier is empty, so the shaded jar lands in `build/libs/`)
- **Versions**: all controlled in `gradle.properties` (plugin, Minecraft, Rebar, Pylon). Minecraft uses `YY.major.minor` format (e.g. `26.3`); the old `1.21.x` format is obsolete

## Kotlin Runtime Rule

The Kotlin stdlib/reflect runtime MUST come from Rebar's library loader (delivered via `join-classpath`); do not load our own copy through `RebarMobsLoader` (`paperLibrary(...)` etc.). Verified 2026-12-12: any self-loaded stdlib — even the same version — crashes at startup with `LinkageError: loader constraint violation ... kotlin.jvm.functions.Function2`, because Rebar itself loads Kotlin and passes Kotlin function types across the plugin boundary (e.g. the command DSL). Therefore keep the Kotlin Gradle plugin version in sync with Rebar's *runtime* stdlib: Rebar 0.47.0-26.3 ships `kotlin-stdlib 2.3.21` (its `paper-libraries.json`; its build script says 2.3.0, the published runtime wins), so the plugin here is `2.3.21`. Decoupling or upgrading further requires changes on the Rebar / guizhanlib-kt side first.

## Commands

- Build and package: `./gradlew clean build`
- Format code: `./gradlew spotlessApply` (mandatory before finishing any code change; also verify type safety with `./gradlew clean build` after code changes)
- Lint via Spotless: ktlint (Kotlin), Google Java Format AOSP (Java)

## Conventions

### Naming

- Kotlin: PascalCase classes, camelCase functions/properties
- NamespacedKey keys: underscore separator (`soul_shard`, `rebar_mobs`)
- Translation keys: match NamespacedKey format (`item.soul_shard.name`, `guide.page.rebar_mobs`)
- Config keys and translation sub-keys: hyphen separator (`auto-update`, `no-mob-type`)
- Placeholder names: `%mob-type%`, `%tier%`

### Code Style

- Minimal changes; preserve public APIs
- New functions: single-purpose, colocated with related code

## Architecture & Patterns

### Item Registration

Use `RebarItemRegistry` DSL with delegated properties:

```kotlin
object RebarMobsItems : RebarItemRegistry(RebarMobs.instance()) {
    val ITEM_NAME by item<CustomItem> { key = ...; material = ... }
}
```

### Data Persistence

Use `persistentItemData` delegated property for ItemStack data:

```kotlin
var data: Type by persistentItemData(KEY, DATATYPE) { defaultValue }
```

### Event Listeners

Place Bukkit Listener in the **direct** companion object of the `RebarItem` subclass. The framework only auto-registers the current class's own companion object, not inherited ones from parent classes:

```kotlin
class MyItem(item: ItemStack) : RebarItem(item) {
    companion object : Listener {
        @EventHandler fun onEvent(e: SomeEvent) { ... }
    }
}
```

### Translation System

- No hard-coded player-visible strings; all translatable
- Language files: `src/main/resources/lang/[LOCALE].yml`
- Placeholders use `%name%` format, NOT `{0}`
- Use `RebarArgument.of("name", value)` for named placeholders
- Only modify `en.yml`; never directly edit other language files (e.g., `zh_CN.yml`)

### Command DSL

Use `baseCommand(plugin, name)` from GuizhanLib-KT. Handlers implement `KommandExecutor`:

```kotlin
baseCommand(plugin, "cmd") {
    subCommand("sub") { execute(MyHandler) }
}
```

## Framework API Reference

For the full upstream API reference, call `skill(name="rebar")` when you need to implement new items, blocks, entities, or commands. **Before implementing anything, always check the upstream Rebar source — do not reinvent boilerplate that already exists.**

## Rules

- **Never suppress type errors** with unsafe casts or suppression annotations unless absolutely unavoidable
- **No external dependencies** without justification
- **Tests/lint**: Only create when explicitly requested
- **i18n changes**: Only modify `en.yml`; other locales are community-maintained
- **Player heads**: Store in `PlayerHead` enum with the hash part in texture URL

## Resources

- Rebar: https://github.com/pylonmc/rebar
- Pylon: https://github.com/pylonmc/pylon
- Soul Shards Despawn (inspiration): https://github.com/0x00002a/Soul-Shards-Despawn
- Mob Lassos (inspiration): https://github.com/Fuzss/mob-lassos

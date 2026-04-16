Crossroads provides public developer jars for integrations and modules.

---

## 📦 Developer Artifacts

- `crossroads-0.1.0-api.jar`
- `crossroads-0.1.0-spi.jar`

---

## 🧩 API Jar

The API jar is intended for:

- plugin integrations
- event listeners
- public Crossroads access helpers

Key public types include:

- `dev.crossroadsmc.crossroads.api.CrossroadsAPI`
- `dev.crossroadsmc.crossroads.api.event.HomeTeleportEvent`

---

## 🔌 SPI Jar

The SPI jar is intended for:

- external Crossroads modules
- service-driven extensions loaded from `plugins/Crossroads/modules`

Key SPI types:

- `dev.crossroadsmc.crossroads.api.module.CrossroadsModule`
- `dev.crossroadsmc.crossroads.api.module.CrossroadsModuleContext`

---

## 📥 Module Loading

Crossroads modules use Java `ServiceLoader`.

Your module jar should include:

```text
META-INF/services/dev.crossroadsmc.crossroads.api.module.CrossroadsModule
```

That file should contain the fully qualified name of your module implementation.

---

## 🧪 Basic Module Example

```java
package example;

import dev.crossroadsmc.crossroads.api.module.CrossroadsModule;
import dev.crossroadsmc.crossroads.api.module.CrossroadsModuleContext;

public final class ExampleModule implements CrossroadsModule {
    @Override
    public String getId() {
        return "example-module";
    }

    @Override
    public void onEnable(CrossroadsModuleContext context) {
        context.getLogger().info("Example module enabled.");
    }
}
```

---

## 📌 Developer Notes

- Keep module IDs stable
- Do not rely on internal implementation classes unless you control both sides
- Rebuild against the current developer jars when the public surface changes
- Make sure module loading is enabled in `config.yml`

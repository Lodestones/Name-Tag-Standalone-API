# Name Tag Standalone API
Give players nicknames and skins from your own plugin, without installing Name Tag.

```gradle
plugins { id 'com.gradleup.shadow' version '9.2.2' }

repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.Lodestones:Name-Tag-Standalone-API:v1.5.0'
}

shadowJar {
    relocate 'gg.lode', 'your.plugin.libs.lode'
    manifest { attributes 'paperweight-mappings-namespace': 'mojang' }
}
```

```java
private INameTagAPI nameTag;

@Override
public void onEnable() {
    nameTag = NameTagStandalone.enable(this);
}

@Override
public void onDisable() {
    NameTagStandalone.disable();
}
```

Runs on Paper 1.21.6 to 26.3. Pass `StandaloneOptions.builder()` to `enable` to change what it does.

- **One copy per server.** If Name Tag is installed, or another plugin already runs this, your calls go to that copy and your options are ignored. Events still reach your listeners. Add `softdepend: [NameTag]` so an installed plugin loads first.
- **Commands** aren't included. Nicks are saved in `plugins/<YourPlugin>/nametag/`.
- **Cloud nicking is off** until you turn it on, because it sends each joining player's UUID, name and IP to lode.gg.
- **bStats** counts servers running a standalone copy under Name Tag's page. Server owners can opt out in `plugins/bStats/config.yml`.
- **`paper-plugin.yml`** plugins need ViaVersion declared, or players can't join when it's installed:

```yaml
dependencies:
  server:
    NameTag: { load: BEFORE, required: false, join-classpath: true }
    ViaVersion: { load: BEFORE, required: false, join-classpath: true }
```

Free for noncommercial use. See [LICENSE](LICENSE).

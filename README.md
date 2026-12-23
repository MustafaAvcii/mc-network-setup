# mc-network-setup

Kendi kurduğum çoklu Minecraft sunucu ağı için kullandığım eklentilerin listesi. Sunucu taraflı config, şifre veya özel `.jar` dosyalarını buraya yüklemiyorum; sıfırdan kurulum yaparken hangi klasöre ne koyduğumu hatırlamak için tutuyorum.

> [!NOTE]
> Bu repo sadece eklenti envanteri ve yapı notları içindir. Ücretli/lisanslı eklenti paketleri ve gizli anahtarlar paylaşılmaz.

---

## Kullanılan Teknolojiler
- **Proxy:** Velocity
- **Sunucu çekirdeği:** Purpur / Paper tabanlı alt sunucular (Java 21)
- **Eklenti ekosistemi:** LuckPerms, ItemsAdder, TAB, ViaVersion, ProtocolLib, packetevents
- **Sürüm kontrolü:** Git & GitHub

---

## 1. Sunucu yapısı

| Katman | Klasör | Ne işe yarıyor |
|---|---|---|
| **Proxy** | `velocity` | Giriş, bakım modu, bot koruması, MOTD ve yönlendirme |
| **AFK Limbo** | `afklimbo` | Boşta kalanlar için hafif bekleme/uyumluluk ortamı |
| **Lobby** | `lobby` | Ana giriş, menüler, NPC/hologram ve anti-cheat |
| **Ana Sunucu** | `towny` | Oyun modu, ekonomi, moderasyon, harita ve sohbet |

---

## 2. Eklentiler

### Velocity (`velocity/plugins`)
- `BungeeAFK-Velocity` (`2.6.5`)
- `limboapi` (`1.2.0`) / `limboauth` (`1.1.14`)
- `Maintenance-Velocity` (`5.1.1`)
- `minimotd-velocity` (`2.2.5`)
- `SkinsRestorer`
- `Sonar-Velocity`
- `voicechat-velocity` (`2.6.26`)

### AFK Limbo (`afklimbo/plugins`)
- `ViaLimbo` (`2026.1.3`)

### Lobby (`lobby/plugins`)
- `BungeeAFK-Tracking` (`2.6.5`), `Chunky-Bukkit` (`1.4.40`)
- `DeluxeHub` (`3.7.2`), `DeluxeMenus` (`1.14.1`)
- `EssentialsX` (`2.22.0`) + Chat/Spawn
- `FancyHolograms`, `FancyNpcs` (`2.13.0`)
- `grimac-bukkit` (`2.3.74`), `ItemsAdder` (`4.0.16`), `LuckPerms-Bukkit` (`5.5.71`)
- `multiverse-core` (`5.8.2`), `VoidGen` (`2.3.9`)
- `nightcore` (`2.13.2`), `packetevents-spigot` (`2.15.1`), `PlaceholderAPI` (`2.12.3`), `ProtocolLib`
- `Skript` (`2.17.2`), `TAB` (`6.3.0`), `ViaVersion` (`5.13.2`), `voicechat-bukkit` (`2.6.25`)
- `worldedit-bukkit` (`7.3.19`), `worldguard-bukkit` (`7.0.13`)

### Ana Sunucu (`towny/plugins`)
- `Towny` (`0.103.2.0`), `TownyChat` (`0.122`), `maptowny` (`2.2.0`), `Dynmap` (`3.7-beta-8-spigot`)
- `AdvancedBan-Bundle` (`2.3.0`), `AevorinReports` (`1.1.3`), `ChatSentinel`
- `Chunky-Bukkit` (`1.4.40`), `DeluxeMenus` (`1.14.1`), `ExcellentCrates` (`6.3.3`)
- `EssentialsX` (`2.22.0`) + Chat/Spawn, `Vault` (`2.1.1-java21`)
- `FancyHolograms`, `FancyNpcs` (`2.13.0`), `grimac-bukkit` (`2.3.74`), `ItemsAdder` (`4.0.16`), `LuckPerms-Bukkit` (`5.5.71`)
- `multiverse-core` (`5.8.2`), `nightcore` (`2.13.2`), `packetevents-spigot` (`2.14.0`), `PlaceholderAPI` (`2.12.3`), `ProtocolLib`
- `SkinsRestorer`, `Skript` (`2.16.2`), `TAB` (`6.3.0`)
- `ViaVersion` (`5.12.3`), `ViaBackwards` (`5.12.3`), `voicechat-bukkit` (`2.6.25`)
- `worldedit-bukkit` (`7.3.19`), `worldguard-bukkit` (`7.0.13`)

---

## 3. Nasıl çalıştırılır?

1. Repoyu klonla:
   ```bash
   git clone [https://github.com/MustafaAvcii/mc-network-setup.git](https://github.com/MustafaAvcii/mc-network-setup.git)

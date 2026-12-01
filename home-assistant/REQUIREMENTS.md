# Requirements: Smart Home (lighting + Alexa)

_Started 2026-12-01. Updated after each interview round._

## Round 0: Scope
- **Approach:** Home Assistant platform as the engine (lights, Alexa, automations), plus a **custom app or dashboard** built on top of it.
  - Why custom: I want my own look and feel, and I want to learn to code.
  - Why not fully custom: building Alexa voice control from scratch needs an Amazon skill and a server reachable from the internet, which conflicts with the "no port forwarding" rule, and every light brand would need its own code.
- **Top goals, in order:** (1) voice control via Alexa, (2) one app for everything, (3) energy saving and security. Schedules and automations are wanted but lower priority.
- **Users:** me plus non-technical people. It must stay simple: voice and wall switches have to keep working.
- **Maintenance:** I enjoy tinkering. The custom app is the tinkering project; the core should stay reliable.

## Round 1: Lighting (part 1)
- **Brands:** TP-Link Tapo/Kasa and Tuya/Smart Life (both Wi-Fi).
- **Hubs:** an Echo with a built-in Zigbee hub (model to confirm). No Hue Bridge and no Zigbee USB dongle.
- **Wall switches:** rarely used, so smart bulbs are fine.
- **Buying more:** maybe later. Keep future purchases in mind.

## Round 1: Lighting (part 2)
- **Echo Zigbee hub:** no lights paired to it. All lights are Wi-Fi through Tapo/Kasa or Smart Life.
- **Count:** 1-5 lights: colour, tunable white and dimmable/plain. Rooms to confirm.
- **Brand apps:** keep only for pairing and firmware updates. Use our app day to day.

## Round 2: Alexa (part 1)
- **Direction:** both. Voice controls the lights through Home Assistant, and Home Assistant can make the Echos speak or announce.
- **Existing links:** lights are not linked to Alexa today. Home Assistant becomes the single source.
- **Cost:** free route only, no Home Assistant Cloud subscription.
- **Echos:** 2-3 devices (models and rooms to confirm).

## Round 2: Alexa (part 2)
- **Internet exposure:** none at all, so no tunnel and no port forwarding.
- **Echo models:** not known yet. Check Alexa app > Devices > Echo & Alexa > device > About.
- **Alexa routines:** none today.
- **Offline voice:** wanted. Voice control should keep working with the internet down.

### Conflict (resolved below)
"Voice via Alexa" + "free" + "no exposure" + "works offline" can't all be met by the standard Alexa routes (the free Alexa skill needs exposure, and Alexa always needs the internet). Candidate routes, to verify against current docs:
- Local bridge (Emulated Hue / Matter bridge): Echo finds Home Assistant on the home network. Free, no exposure, but historically less reliable.
- Brand skills linked straight to Alexa (Tapo, Smart Life): simple, and works even when the server is off, but bypasses Home Assistant names and groups.
- Home Assistant local voice (Assist + a voice speaker): fully offline, no Alexa. Needs extra hardware.

## Round 2: Alexa (decisions)
- **Voice route:** local bridge. Home Assistant shows up to the Echos as a local hub (Matter bridge or Emulated Hue, to pick after checking current docs). Free, no internet exposure.
- **Offline voice:** Home Assistant's local voice assistant (Assist + a voice speaker) is in the main plan, alongside Alexa. Hardware to price.
- **Announcements:** skipped, no unofficial Amazon-login integration. Notifications go to phones instead.

## Round 3: Hosting (part 1)
- **Dual-boot issue:** solved with a separate small always-on box (Raspberry Pi 5 or mini PC) that runs Home Assistant. `jserver` can keep dual-booting.
- **Network:** `jserver` is on Wi-Fi and already has a reserved IP on the GigaBox. The new box needs its own reservation.
- **Install type:** Home Assistant as a Docker container, not HA OS. Extras (Matter server, voice, backups) run as separate containers. Accepted as tinkering.

## Round 3: Hosting (part 2)
- **Box:** an N100-class mini PC (8-16 GB RAM, SSD) running Debian + Docker. Prices to confirm.
- **Network:** the mini PC goes on Ethernet to the GigaBox, with a reserved IP.
- **jserver's role:** develop/host the custom app, and store Home Assistant backups on `/srv/data`.
- **Risk:** if the custom app is *hosted* on jserver, it goes offline when the PC is in Windows. Consider developing on jserver but running the app on the mini PC (revisit in Round 5).

## Round 4: Automations and behaviour
- **Automations:** sunset/sunrise lighting, arrive/leave home, bedtime and wake-up, away simulation.
- **Scenes:** Evening, Movie, Night, All off.
- **Presence:** each person installs the Home Assistant Companion app (GPS). Location goes to our own server only.
- **Failure behaviour:** lights always work as normal bulbs from the wall switch, and Home Assistant sends phone alerts for problems (e.g. a bulb unreachable).
- **Still needed:** which rooms the lights are in.

## Round 5: Interfaces and access
- **Rooms:** not known yet. Check the Tapo and Smart Life apps.
- **Controls:** phone (custom app + Companion app as backup), voice, and a TV dashboard.
- **Remote access:** none, home network only.
- **Custom app hosting:** on jserver. Accepted that it's down while gaming, with the Companion app as fallback.
- **Risk:** with no remote access, phones can't report location while away. So "leave home" and away simulation won't trigger until a phone is back on home Wi-Fi, and "arrive home" fires on Wi-Fi reconnect (possibly after you're inside).

## Round 6: Network, privacy, reliability
- **Pi-hole:** OK to add specific allowlist entries when needed, each logged in BUILD_LOG.md.
- **Local vs cloud:** local where possible (Tapo local). Tuya cloud only for devices that can't be local. Future purchases favour local-capable devices.
- **Backups:** weekly, to jserver `/srv/data` (when it's in Debian), plus a copy on the mini PC.
- **Updates:** manual, about monthly, after a backup and reading the release notes.
- **Presence fix:** no remote access. Away simulation uses a manual "Away mode" (button or voice). "Arrive home" fires on Wi-Fi reconnect.
- **TV dashboard:** on the TV connected to jserver (down while gaming).
- **AI assistant:** maybe later, as a tinkering phase.

---

# Summary (awaiting approval)

| Area | Decision |
|---|---|
| Platform | Home Assistant (Docker) on a new always-on N100 mini PC, Ethernet, reserved IP |
| Custom app | Own design, developed and hosted on jserver. Companion app is the fallback |
| Lights | 1-5 Wi-Fi lights (Tapo/Kasa local, Tuya local where possible) |
| Alexa voice | Local bridge (Matter bridge or Emulated Hue). Free, no exposure |
| Offline voice | Home Assistant Assist + local voice speaker |
| Announcements | None. Phone notifications instead |
| Automations | Sunset/sunrise, arrive home, bedtime/wake-up, manual away simulation |
| Scenes | Evening, Movie, Night, All off |
| Access | Home network only, no remote access |
| Backups / updates | Weekly to jserver `/srv/data` + local copy. Manual monthly updates |

## Risks and conflicts
1. **Local Alexa bridge reliability:** less polished than the official routes. Matter needs a Matter-capable Echo. To verify in current docs.
2. **Tuya cloud-only devices** won't work offline, so offline voice can't control them.
3. **jserver downtime:** the custom app, TV dashboard and backup target are all unavailable while gaming. Lights, voice and automations keep working on the mini PC.
4. **Costs:** mini PC (about €120-180) + voice speaker (price to confirm). Software is free.
5. **No remote access:** no control or alerts while away, and "arrive home" may fire late.

## Still to find out
- Echo models and rooms (Alexa app > Devices > Echo & Alexa > device > About).
- Which room each light is in, and exact bulb models (Tapo / Smart Life apps).

<p align="center">
  <img src="images/banner.png" alt="Trốn Tìm — multiplayer 3D hide-and-seek" width="100%" />
</p>

<h1 align="center">Trốn Tìm 3D</h1>

<p align="center">
  A multiplayer 3D hide-and-seek game that runs in the browser — on PC, phone and tablet, no install needed.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white" alt="Godot 4" />
  <img src="https://img.shields.io/badge/GDScript-355570?style=flat-square&logo=godotengine&logoColor=white" alt="GDScript" />
  <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="WebSocket" />
  <img src="https://img.shields.io/badge/Web_%2F_PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="Web / PWA" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
</p>

> [!NOTE]
> This repository is a **showcase only** — screenshots and a description of the game. The source code is private.

---

## 🎮 About the game

One player creates a room and shares a 4-character code (or an invite link) with friends — up to **10 players** per room.

- **Hide phase:** the seeker's screen is blacked out for 30 seconds while everyone runs off to hide.
- **Seek phase:** the seeker has 5 minutes to tag every hider. Tagging through a wall or a fence doesn't count.
- **Sneak or run:** running and jumping make footstep sounds that everyone nearby can hear. Walk slowly to stay silent, crouch behind jars and fences, or crawl into bushes and haystacks to disappear.
- **House rules:** the host picks the map, the number of seekers (1–3), hide / seek time, how the seeker is chosen, and can turn villain skills on or off.

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="images/screens/pho_hoi.jpg" alt="Ông Kẹ hunting in the old town of Phố Hội" /><br/><sub>Ông Kẹ on the hunt in <b>Phố Hội</b></sub></td>
    <td width="50%"><img src="images/screens/be_boi.jpg" alt="Pool party map" /><br/><sub>Pool party at <b>Tiệc bể bơi</b></sub></td>
  </tr>
  <tr>
    <td><img src="images/screens/tram_khong_gian.jpg" alt="Kỵ Sĩ Lam on the space station" /><br/><sub>Kỵ Sĩ Lam next to the reactor of <b>Trạm Không Gian</b></sub></td>
    <td><img src="images/screens/thanh_pho_noi.jpg" alt="Kỹ Sư Cú launching a drone in the floating city" /><br/><sub>Kỹ Sư Cú launching a drone over <b>Thành phố nổi</b></sub></td>
  </tr>
  <tr>
    <td><img src="images/screens/nhat_nguyet.jpg" alt="Bù Nhìn in the temple courtyard" /><br/><sub>Bù Nhìn in the courtyard of <b>Đền Nhật Nguyệt</b></sub></td>
    <td><img src="images/screens/van_phong.jpg" alt="The abandoned office maze" /><br/><sub>The endless yellow halls of <b>Văn Phòng Bỏ Hoang</b></sub></td>
  </tr>
</table>

### Menu & lobby

<table>
  <tr>
    <td width="50%"><img src="images/screens/menu.jpg" alt="Main menu" /><br/><sub>Main menu: create a room or join one with a code</sub></td>
    <td width="50%"><img src="images/screens/lobby.jpg" alt="Lobby stage with 10 players" /><br/><sub>The lobby stage with a full room of 10 players</sub></td>
  </tr>
  <tr>
    <td><img src="images/screens/map_picker.jpg" alt="Map picker" /><br/><sub>The host picks a map (or lets fate decide)</sub></td>
    <td><img src="images/screens/character_picker.jpg" alt="Character picker" /><br/><sub>24 blocky characters to choose from</sub></td>
  </tr>
</table>

## 👹 Villains

Before the hunt starts, each seeker picks a **villain**. Every villain has a *search* skill to find hiders and a *catch* skill to grab them — and every one of them can be countered.

<table>
  <tr>
    <td align="center" width="16%"><img src="images/villains/ong_ke.png" width="96" /><br/><b>Ông Kẹ</b><br/><sub>Tracker</sub></td>
    <td align="center" width="16%"><img src="images/villains/ma_da.png" width="96" /><br/><b>Ma Da</b><br/><sub>Ambusher</sub></td>
    <td align="center" width="16%"><img src="images/villains/bu_nhin.png" width="96" /><br/><b>Bù Nhìn</b><br/><sub>Trapper</sub></td>
    <td align="center" width="16%"><img src="images/villains/ky_su_cu.png" width="96" /><br/><b>Kỹ Sư Cú</b><br/><sub>Aerial scout</sub></td>
    <td align="center" width="16%"><img src="images/villains/ky_si_lam.png" width="96" /><br/><b>Kỵ Sĩ Lam</b><br/><sub>Patrolling clone</sub></td>
    <td align="center" width="16%"><img src="images/villains/quy_soi.png" width="96" /><br/><b>Quỷ Sói</b><br/><sub>Chaser</sub></td>
  </tr>
</table>

| Villain | Search skill | Catch skill |
|---|---|---|
| **Ông Kẹ** (the Bogeyman) | *Sniff* — reveals fresh footprints nearby | *Sack throw* — ties up the first hider hit |
| **Ma Da** (the water ghost) | *Call* — briefly outlines every hider within 25 m | *Shadow dive* — turns faint and fast, leaving puddles behind |
| **Bù Nhìn** (the Scarecrow) | *Watcher* — plants little scarecrows with a red cone of sight | *Swap* — teleports to one of its watchers |
| **Kỹ Sư Cú** (the Owl Engineer) | *Drone* — flies a free-roaming drone with a searchlight | *Owl strike* — an owl that chases and stuns the nearest hider |
| **Kỵ Sĩ Lam** (the Blue Knight) | *Clone* — a patrolling clone with a blue vision cone; press again to teleport to it | *Dash* — lunges 8 m and grabs anyone on the way |
| **Quỷ Sói** (the Werewolf) | *Red eye* — reveals hiders within 18 m | *Gallop* — drops to all fours and runs 1.8× faster |

<p align="center">
  <img src="images/screens/villain_picker.jpg" alt="Villain picker shown to the seeker during the hide phase" width="85%" /><br/>
  <sub>The seeker picks a villain while everyone else is hiding</sub>
</p>

## 🗺️ Maps

10 hand-built maps, from a Vietnamese old town to a space station and a floating city. Several have their own mechanics: rising tides, ziplines, teleport gates, rotating stone doors, a rolling boulder, a solar eclipse that plunges the map into darkness, and an office maze with flickering lights.

<table>
  <tr>
    <td align="center" width="33%"><img src="images/maps/pho_hoi.png" /><br/><b>Phố Hội</b><br/><sub>Old town, river and rice village</sub></td>
    <td align="center" width="33%"><img src="images/maps/mien_tay.png" /><br/><b>Miền Tây</b><br/><sub>Mekong delta, floating market</sub></td>
    <td align="center" width="33%"><img src="images/maps/be_boi.png" /><br/><b>Tiệc bể bơi</b><br/><sub>Pool party with a hedge maze</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/maps/bac_thang.png" /><br/><b>Ruộng bậc thang</b><br/><sub>Rice terraces</sub></td>
    <td align="center"><img src="images/maps/tram_khong_gian.png" /><br/><b>Trạm Không Gian</b><br/><sub>Space station with teleport gates</sub></td>
    <td align="center"><img src="images/maps/tan_tich.png" /><br/><b>Tàn tích cổ đại</b><br/><sub>Jungle ruins, stone doors, rolling boulder</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/maps/thanh_pho_noi.png" /><br/><b>Thành phố nổi</b><br/><sub>Floating city, rising tide, ziplines</sub></td>
    <td align="center"><img src="images/maps/nhat_nguyet.png" /><br/><b>Đền Nhật Nguyệt</b><br/><sub>Temple with a day / eclipse cycle</sub></td>
    <td align="center"><img src="images/maps/ban_suong.png" /><br/><b>Bản Sương</b><br/><sub>Misty forest village</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/maps/van_phong_bo_hoang.png" /><br/><b>Văn Phòng Bỏ Hoang</b><br/><sub>Abandoned office maze</sub></td>
    <td></td>
    <td></td>
  </tr>
</table>

## 📱 Play anywhere

- **PC / Mac:** keyboard and mouse, FPS-style camera.
- **Phone & tablet:** touch controls (virtual stick, jump, crouch and skill buttons) in landscape mode.
- **iPhone:** installs to the home screen as a PWA. **Android:** also available as an app build.
- Graphics quality presets for low-end devices, voice chat and text chat in the room.

## 🛠️ Under the hood

- **Engine:** Godot 4, written entirely in GDScript.
- **Networking:** server-authoritative over WebSocket. A single binary runs as the dedicated server, the game client, or a headless test bot.
- **Fair play:** line of sight and hits are checked on the server against the real map geometry, so you can't be tagged through a wall.
- **Synced worlds:** moving obstacles, tides and eclipses are pure functions of server time, so every player sees the same thing without extra network traffic.
- **Audio:** all sound effects and background music are synthesized in code.
- **Testing:** unit tests for game rules and maps, plus an end-to-end test where a real server and bots play full rounds, including reconnects.

---

<p align="center"><sub>© haulv171001 · All rights reserved. Screenshots and artwork may not be reused without permission.</sub></p>

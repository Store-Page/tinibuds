# Mooshi 1.4.1 — ASO & Play Console update pack

**App:** Mooshi: Shimeji Screen Pets  
**Package:** `com.androidapp.mooshi.ah_shimeji.my_screen_pet`  
**Version:** 1.4.1 (versionCode 167)  
**Diff:** 1.4.0 (`targetSdk` 35, code 161) → 1.4.1 (`targetSdk` 36, code 167)

Listing live (1.4.0): title *Mooshi: Shimeji Screen Pets* · short desc chỉ nói screen pet · category Personalization · Everyone · Contains ads + IAP.

**What’s new (11 locale, dán Play Console):** `docs/RELEASE_NOTES_1.4.1_PLAY_STORE_TIER1_TIER2.md`

---

## 0. Trước khi submit (code)

1. `OverlayService.startForeground()` phải truyền `FOREGROUND_SERVICE_TYPE_SPECIAL_USE` (giống `ShimejiService`). Target 36 / Android 14+ dễ crash khi bật Emoji Battery.
2. Nên hẹp `accessibilityEventTypes` từ `typeAllMask` xuống `typeWindowStateChanged` — service chỉ dùng event này.
3. Không thêm `QUERY_ALL_PACKAGES`. Hidden apps: nếu list trống trên API 30+, thêm `<queries>` launcher intent.
4. Không set `isAccessibilityTool=true`.
5. **Battery troll (fake %)** không ghi listing, không quay video review.

---

## 1. Permission — không thêm `uses-permission` mới

| Quyền | 1.4.0 | 1.4.1 | Play Console |
|---|---|---|---|
| `SYSTEM_ALERT_WINDOW` | Mascot overlay | Pet + Emoji Battery | Giữ. Video overlay cover cả 2. |
| `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE` | `ShimejiService` | Thêm `OverlayService` (cùng type) | **Cập nhật form FGS specialUse.** |
| Accessibility (`BIND_ACCESSIBILITY_SERVICE`) | Không | **Mới** — `EmojiBatteryAccessibilityService` | **Form mới + video.** Không khai accessibility tool. |
| `POST_NOTIFICATIONS` | Có | Có | Không đổi. |
| `RECEIVE_BOOT_COMPLETED` | Có | Thêm receiver emoji overlay | Không form mới. |
| Storage | READ/WRITE không giới hạn SDK | READ maxSdk 32, WRITE maxSdk 28 | **Tốt.** Không xin `READ_MEDIA_*`. Custom mascot = system picker. |
| `QUERY_ALL_PACKAGES` | Không | **Không thêm** | Đúng. |

**Không thêm:** `READ_PHONE_STATE`, `ACCESS_WIFI_STATE`, `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`, `QUERY_ALL_PACKAGES`, `MANAGE_EXTERNAL_STORAGE`.

Play Store “Permissions” trên listing lấy từ APK. User 1.4.1 sẽ thấy **Accessibility** lần đầu — listing + privacy policy phải giải thích rõ.

---

## 2. Play Console declarations

Thứ tự: Policy → App content.

### A. Accessibility API — mới, blocker

**Không** đánh dấu app là accessibility tool.

**Declaration (EN, dán form):**

```
Mooshi uses AccessibilityService only to draw a user-chosen emoji battery on the status bar via TYPE_ACCESSIBILITY_OVERLAY. SYSTEM_ALERT_WINDOW cannot draw over the status bar, so Accessibility is required for this optional feature.

The service does not read screen content, messages, passwords, or notifications (canRetrieveWindowContent=false). It only observes window-state package names locally so the overlay can be hidden in apps the user selects. Battery level is read from the public ACTION_BATTERY_CHANGED broadcast.

Users see an in-app disclosure, must agree, then grant Display over other apps and Accessibility. They can turn the service off anytime in system settings. Overlay and accessibility are not required to use screen pets.
```

**Video (YouTube unlisted, ads off):** Home → Emoji Battery → màn giải thích + checkbox → Overlay → Accessibility → pin hiện trên status bar → Hidden apps → tắt service trong Settings. Không quay troll/fake battery.

### B. Foreground service `specialUse` — cập nhật, không tạo type mới

Cùng type, thêm use case. Cover **cả hai** service.

**Description:**

```
specialUse is used for two user-chosen overlays:

1) ShimejiService — keeps the selected screen pet visible on top of other apps after the user leaves Mooshi.
2) OverlayService — keeps the optional emoji-battery overlay alive (notification with Turn off). Drawing on the status bar is done by EmojiBatteryAccessibilityService; this FGS only keeps the feature running.

Neither task fits media, location, or data-sync types. If the system defers or interrupts these services, the pet and/or battery overlay disappear until the user opens the app again. Users start each overlay from in-app controls and can stop them from the persistent notification or app settings.
```

**Use case (custom):** persistent decorative overlay chosen by the user (screen pet + optional emoji battery).

Manifest subtype (đã có, khớp form):

- Pet: *Keeps the mascot overlay visible on top of other apps while the user is outside this app.*
- Battery: *Persistent status-bar battery emoji overlay chosen by the user.*

### C. Form khác

| Form | Việc 1.4.1 |
|---|---|
| Display over other apps | Giữ. Nêu thêm: vẽ pet **và** thanh pin (Emoji Battery vẫn cần overlay permission). |
| Photos and videos | **Không** dùng `READ_MEDIA_*`. Form = không broad photo access; custom mascot = system picker. |
| All files / SMS / QUERY_ALL | Không. |
| Ads / IAP | Không đổi. |
| Target API 36 | Đúng deadline Play 31/08/2026. |
| Financial features (Oct 2025) | Mọi app phải khai — nếu trống, update bị chặn. |
| IARC Everyone | Không đổi. Không advertise troll mode. |

---

## 3. Data safety & privacy policy

Listing đang **No data collected / No data shared with third parties** trong khi app có AdMob, AppLovin, Facebook SDK, AppsFlyer — nợ cũ, không phát sinh từ Emoji Battery.

Accessibility **không** thu thập off-device nếu package name chỉ dùng local. Không cần thêm data type Accessibility trên Data safety nếu không gửi đi.

**Bắt buộc cập nhật privacy policy**  
URL in-app: `https://sites.google.com/view/mooshi-mypetonscreen/privacy-policy`

Đoạn thêm (EN):

```
Emoji Battery (optional). To draw a custom battery on the status bar, Mooshi may ask for Display over other apps and Accessibility. Accessibility is used only to place and show the battery overlay. Mooshi does not read your screen content, messages, passwords, or notifications, and does not collect personal data through this service. You can disable it anytime in Android Accessibility settings. Screen pets work without Accessibility.
```

---

## 4. Store listing copy

Giới hạn Play: title ≤ 30 · short ≤ 80 · full ≤ 4000.

### Title (giữ)

```
Mooshi: Shimeji Screen Pets
```

27 ký tự. Giữ brand search “shimeji”.  
A/B optional (28): `Mooshi: Pets & Emoji Battery` — cân nhắc cannibalize app cùng publisher *Customize Icon - Emoji Battery*.

### Short description

**en-US (dán default):**

```
Shimeji screen pets plus emoji battery — customize your status bar overlay.
```

| Locale | Short description (≤80) |
|---|---|
| en-US | Shimeji screen pets plus emoji battery — customize your status bar overlay. |
| en-GB | Shimeji screen pets plus emoji battery — customise your status bar overlay. |
| es-ES | Mascotas shimeji y batería emoji: personaliza la barra de estado. |
| es-419 | Mascotas shimeji y batería emoji: personaliza la barra de estado. |
| fr-FR | Pets shimeji et batterie emoji : personnalisez la barre d’état. |
| fr-CA | Pets shimeji et batterie emoji : personnalisez la barre d’état. |
| pt-BR | Pets shimeji e bateria emoji: personalize a barra de status. |
| pt-PT | Pets shimeji e bateria emoji: personalize a barra de estado. |
| zh-CN | Shimeji桌宠 + 表情电池，自定义状态栏电量显示。 |
| zh-HK | Shimeji桌寵 + 表情電池，自訂狀態列電量顯示。 |
| zh-TW | Shimeji桌寵 + 表情電池，自訂狀態列電量顯示。 |

### Full description — en-US (dán đè 1.4.0)

Không ghi fake battery / troll. Có đoạn overlay + accessibility (giảm 1★ “spyware”).

```
Mooshi turns your phone into a lively playground for cute screen pets — and now a custom emoji battery on your status bar. Pick a companion that walks on your display, then dress up the battery icon with emoji, themes, and colors.

✨ SCREEN PETS ✨

Interactive: tap, drag, and play with pets that react on your screen.
Unobtrusive: they stay around the edges so your other apps stay usable.
Customize: swap characters, size, and walk speed.

✨ EMOJI BATTERY (NEW) ✨

Replace the default battery with a cute emoji or themed design.
Mix layers, colors, notch style, and status-bar icons.
Hide the battery overlay in selected apps when you need a clean screen.

The emoji battery is drawn over the status bar. That needs two optional permissions you control: Display over other apps, and Accessibility. Mooshi uses Accessibility only to place the battery bar. It does not read your screen, messages, passwords, or notifications, and it does not collect personal data for this feature. You can turn it off anytime in system settings. Screen pets do not require Accessibility.

✨ KEY FEATURES ✨

Large pet library — anime, cute, and quirky designs.
Quick controller — show, hide, or run several pets at once.
App overlay — pets can appear over chats, home screen, and other apps.
Live wallpaper — optional Mooshi wallpaper.
Favorites and daily characters.

How to start: choose a pet, grant overlay if you want them on other apps, then optionally open Emoji Battery and follow the on-screen steps.

Download Mooshi and make your phone feel personal, playful, and alive.
```

### Full description — locales khác

Dán vào Manage translations tương ứng. Cùng cấu trúc, cùng disclaimer quyền.

**es-ES / es-419**

```
Mooshi convierte tu teléfono en un espacio para mascotas de pantalla — y ahora una batería emoji en la barra de estado. Elige un compañero que camina por la pantalla y personaliza el icono de batería con emojis, temas y colores.

✨ MASCOTAS DE PANTALLA ✨

Interactivo: toca, arrastra y juega; reaccionan a tu toque.
Discretas: se mueven por los bordes para no tapar tus apps.
Personaliza tamaño, velocidad y personaje.

✨ EMOJI BATTERY (NUEVO) ✨

Sustituye la batería del sistema por un emoji o un diseño temático.
Combina capas, colores, estilo de notch e iconos de la barra de estado.
Oculta la superposición en las apps que elijas.

La batería emoji se dibuja sobre la barra de estado. Hace falta dos permisos opcionales: Mostrar sobre otras apps y Accesibilidad. Mooshi usa Accesibilidad solo para colocar la barra. No lee la pantalla, mensajes, contraseñas ni notificaciones, y no recopila datos personales con esta función. Puedes desactivarla en Ajustes. Las mascotas no requieren Accesibilidad.

✨ FUNCIONES ✨

Gran biblioteca de personajes.
Control rápido: mostrar, ocultar o usar varias mascotas.
Superposición sobre chats, inicio y otras apps.
Fondo de pantalla Mooshi opcional.
Favoritos y personajes diarios.

Empieza eligiendo una mascota. Si quieres verla sobre otras apps, concede la superposición. Luego, si quieres, abre Emoji Battery y sigue los pasos en pantalla.
```

**fr-FR / fr-CA**

```
Mooshi transforme votre téléphone en terrain de jeu pour des mascottes d’écran — et maintenant une batterie emoji dans la barre d’état. Choisissez un compagnon qui se déplace à l’écran, puis personnalisez l’icône de batterie avec des emojis, des thèmes et des couleurs.

✨ MASCOTTES D’ÉCRAN ✨

Interactif : touchez, déplacez, jouez ; elles réagissent.
Discret : elles restent sur les bords pour ne pas géner vos apps.
Personnalisez taille, vitesse et personnage.

✨ EMOJI BATTERY (NOUVEAU) ✨

Remplacez la batterie système par un emoji ou un thème.
Mélangez calques, couleurs, encoche et icônes de barre d’état.
Masquez la superposition dans les apps de votre choix.

La batterie emoji est dessinée sur la barre d’état. Deux autorisations optionnelles : affichage sur d’autres apps, et Accessibilité. Mooshi n’utilise l’Accessibilité que pour placer la barre. L’app ne lit pas l’écran, les messages, les mots de passe ni les notifications, et ne collecte pas de données personnelles via cette fonction. Vous pouvez la désactiver dans les réglages. Les mascottes n’ont pas besoin de l’Accessibilité.

✨ FONCTIONS ✨

Grande bibliothèque de personnages.
Contrôle rapide : afficher, masquer ou lancer plusieurs mascottes.
Superposition sur les discussions, l’accueil et d’autres apps.
Fond d’écran Mooshi optionnel.
Favoris et personnages du jour.

Choisissez une mascotte, accordez la superposition si vous voulez la voir ailleurs, puis ouvrez Emoji Battery si vous le souhaitez.
```

**pt-BR**

```
O Mooshi transforma o celular em um espaço para pets na tela — e agora uma bateria emoji na barra de status. Escolha um companheiro que anda na tela e personalize o ícone da bateria com emojis, temas e cores.

✨ PETS NA TELA ✨

Interativo: toque, arraste e brinque; eles reagem.
Discretos: ficam nas bordas para não atrapalhar os apps.
Personalize tamanho, velocidade e personagem.

✨ EMOJI BATTERY (NOVO) ✨

Troque a bateria do sistema por um emoji ou um visual temático.
Misture camadas, cores, recorte (notch) e ícones da barra.
Oculte a sobreposição nos apps que você escolher.

A bateria emoji é desenhada sobre a barra de status. São duas permissões opcionais: Exibir sobre outros apps e Acessibilidade. O Mooshi usa Acessibilidade só para posicionar a barra. Não lê a tela, mensagens, senhas nem notificações, e não coleta dados pessoais com este recurso. Você pode desligar quando quiser. Os pets não precisam de Acessibilidade.

✨ RECURSOS ✨

Grande biblioteca de personagens.
Controle rápido: mostrar, ocultar ou usar vários pets.
Sobreposição em chats, tela inicial e outros apps.
Papel de parede Mooshi opcional.
Favoritos e personagens do dia.

Comece escolhendo um pet. Se quiser vê-lo sobre outros apps, conceda a sobreposição. Depois, se quiser, abra Emoji Battery e siga os passos na tela.
```

**pt-PT** — đổi “celular/apps/recurso” → “telemóvel/aplicações/funcionalidade”; “Papel de parede” giữ; “barra de status” → “barra de estado”.

**zh-CN**

```
Mooshi 让手机变成可爱桌宠的小舞台，现在还可以自定义状态栏表情电池。选一只会在屏幕上走动的伙伴，再用表情、主题和颜色装扮电池图标。

✨ 屏幕宠物 ✨

可互动：点按、拖动，桌宠会回应。
不挡操作：它们待在边缘，不影响其他应用。
可调大小、速度和角色。

✨ Emoji Battery（新） ✨

用表情或主题替换系统电池图标。
搭配图层、颜色、刘海样式和状态栏图标。
可在指定应用中隐藏该悬浮层。

表情电池画在状态栏上方。这需要两项可选权限：显示在其他应用的上层，以及无障碍。Mooshi 仅用无障碍来放置电池条，不会读取屏幕内容、消息、密码或通知，也不会通过此功能收集个人数据。可随时在系统设置中关闭。使用桌宠不需要无障碍。

✨ 功能 ✨

丰富角色库。
快速控制：显示、隐藏或同时使用多只桌宠。
可叠在聊天、桌面和其他应用上。
可选 Mooshi 动态壁纸。
收藏与每日角色。

先选一只宠物；若要在其他应用上显示，请授予悬浮窗权限。如需自定义电池，打开 Emoji Battery 并按屏幕提示操作。
```

**zh-TW / zh-HK**

```
Mooshi 讓手機變成可愛桌寵的小舞台，現在還可以自訂狀態列表情電池。選一隻會在螢幕上走動的夥伴，再用表情、主題和顏色裝扮電池圖示。

✨ 螢幕寵物 ✨

可互動：點按、拖曳，桌寵會回應。
不擋操作：牠們待在邊緣，不影響其他 App。
可調大小、速度與角色。

✨ Emoji Battery（新） ✨

用表情或主題取代系統電池圖示。
搭配圖層、顏色、瀏海樣式與狀態列圖示。
可在指定 App 隱藏此疊加層。

表情電池畫在狀態列上方。這需要兩項可選權限：顯示在其他應用程式上層，以及輔助使用。Mooshi 僅用輔助使用來放置電池條，不會讀取螢幕內容、訊息、密碼或通知，也不會透過此功能收集個人資料。可隨時在系統設定關閉。使用桌寵不需要輔助使用。

✨ 功能 ✨

豐富角色庫。
快速控制：顯示、隱藏或同時使用多隻桌寵。
可疊在聊天、桌面與其他 App 上。
可選 Mooshi 動態桌布。
收藏與每日角色。

先選一隻寵物；若要在其他 App 上顯示，請授予懸浮視窗權限。如需自訂電池，打開 Emoji Battery 並依畫面步驟操作。
```

---

## 5. What’s new

Dán nguyên khối trong `docs/RELEASE_NOTES_1.4.1_PLAY_STORE_TIER1_TIER2.md` vào **Release → What's new in this release?**. Chỉ giữ locale đã bật trong Manage translations.

Không dùng `<de>`, `<ja>`, `<ko>`, … — Play báo *Unsupported language translation found*.

---

## 6. Screenshot / graphic

Listing 1.4.0 chỉ có pet. 1.4.1 cần asset mới:

| Asset | Gợi ý |
|---|---|
| Phone screenshots (thêm 2–4) | 1) pin emoji trên status bar 2) editor layers/màu 3) màn quyền (disclosure, không sợ) 4) pet + pin cùng frame nếu được |
| Feature graphic 1024×500 | Có thể thêm dòng “Emoji Battery” |
| Preview video | Cùng clip form Accessibility (unlisted, tắt ads) |

Không screenshot troll / fake %.

---

## 7. Thứ tự submit

1. Sửa FGS `startForeground` + (nên) hẹp a11y event types.  
2. Cập nhật privacy policy (đoạn Accessibility).  
3. Form Accessibility + video.  
4. Cập nhật form FGS specialUse + Display over other apps.  
5. Dán short/full description + What’s new + screenshot.  
6. Upload AAB 1.4.1 (versionCode 167, targetSdk 36).

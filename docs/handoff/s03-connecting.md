# 3 · Connecting, failures and loading

<!-- node pages/screens/build.js --handoff s3 (prime-game-ui, pages/screens/src/s03-connecting.json); generated, do not edit by hand -->

The styled connecting, failures and loading screen from the UI track (xperiaroco2/prime-game-ui), as a Godot 4.7.2 node tree for the 1920×1080 reference.

- **Source:** `pages/screens/src/s03-connecting.json`; the review page is `pages/screens/screens.html#s3`; the wireframe is section `s3` («Підключення й завантаження»).
- **Theme:** the Toy pack ui-2.5.10 (`dist/pack/toy.pack.json`); the variations below are `theme_type_variation` names.
- **World behind the UI** (not UI): black, no world (intro, outro, loading).
- **How to read it:** the roots are children of the screen's full-rect root `Control`; every property not listed keeps Godot's default; sizes and offsets are reference px. In a state's **Shown** list, the first node of each subtree gives its path from the screen root.
- **Texts** are keys of `copy/strings.csv`, and the language switches live (the Esc menu's Settings). A plain key is set as `text` and translates itself. A key with placeholders, a plural key (`tr_n`) and a key drawn in pieces are set from code with `auto_translate_mode = DISABLED`: `tr()`, then `String.format()` with the data (the samples below), rebuilt on `NOTIFICATION_TRANSLATION_CHANGED`. A "text from data" (names, the room code, times, numbers) is set in code and never translated (`auto_translate_mode = DISABLED`).

One screen on the opaque night backdrop for the join (its steps and each failure in plain words), a session that ended (lost, map failed, error), a host that could not start, and the map loading with the players and a tip or a how-to card. Leaving (left, closed) shows nothing here: straight back to the ship (the game boots into the ship; the suit menu, s5, joins and hosts). Every text is rebuilt on NOTIFICATION_TRANSLATION_CHANGED. Open (the engineer's design): whether loading shows the aliens' flight to Earth (m8 §1). The how-to card holds as many frames as its task needs and scrolls sideways when they do not fit (the engineer, 2026-10-22); its art is a placeholder here (below).

## States

| State | Page label | What it shows |
|---|---|---|
| `finding` | Пошук | A code join, step FINDING; the host's name is not known yet. CONNECTING looks the same with connect.step.connecting. |
| `connecting-direct` | Напряму | A Direct join (LAN or VPN): it starts at CONNECTING, shows no code row and no address. |
| `joined` | Вхід | Step JOINED; the host's lobby name has arrived (#214). |
| `fail-no-room` | Немає гри | no_room |
| `fail-started` | Раунд іде | joins_closed |
| `fail-version` | Версія | wrong_version, wrong_content, service_refused, unknown_map; the two version lines when known. |
| `fail-full` | Повне лобі | full |
| `fail-service` | Сервіс | service_unreachable |
| `fail-unreachable` | Немає звʼязку | host_unreachable |
| `fail-no-answer` | Не відповідає | connect_failed (a Direct join) |
| `lost` | Втрачено | host_lost: a running session ended (from the lobby or a round). |
| `map-failed` | Мапа | load_failed, load_deadline |
| `error` | Помилка | row_error, own_client_malformed, own_client_disconnected |
| `host-failed` | Не створено | cannot_host: Host (with a code or directly) could not start. |
| `load` | Завантаження | From the Loading phase until pre game (s6): this machine's progress, the players, one random tip. |
| `load-card` | З карткою | As load, with the how-to card of a task type in this round the player has not completed instead of the players and the tip. |

## Node tree in `finding`

- **Night** `Panel` · variation `ToyBackdropNight` · anchors `full_rect`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both
  - Note: Opaque; the style's darkest, used as the decided black. mouse_filter STOP, so nothing behind it takes input.
- **Connecting** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (960, 0)
  - Note: Shown from Join until the lobby (s4) or a failure, as one quiet tile (the target page's tile language): the step in small capitals over the title, the time since Join at the right; at the foot, a code join shows the code, a Direct join shows no address and no code.
  - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
    - **Top** `HBoxContainer` · variation `ToyRowTwentyFour` · gaps from the variation: separation 24
      - **Spinner** `Panel` · variation `ToySpinner` · size flags vertical `SIZE_SHRINK_CENTER` · custom_minimum_size (135, 135) = Vector2(get_theme_constant("width", "ToySpinner"), get_theme_constant("height", "ToySpinner"))
        - Note: Turns once a second about its centre (pivot_offset_ratio 0.5, 0.5); half speed under reduced motion.
      - **Texts** `VBoxContainer` · variation `ToyColumnEight` · size flags horizontal `SIZE_EXPAND_FILL` · gaps from the variation: separation 8
        - **Step** `Label` · variation `ToyKicker` · text `connect.step.finding`: en "Finding the game" · uk "Пошук гри"
          - Note: JoinProgress.step(): FINDING -&gt; connect.step.finding, CONNECTING -&gt; connect.step.connecting, JOINED -&gt; connect.step.joined. A Direct join starts at CONNECTING. The tile's head; the game sets uppercase = true.
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (660, 0) · text `connect.connecting_unnamed`: en "Connecting…" · uk "Підключення…" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: connect.connecting_unnamed until the host's lobby name arrives (#214), then connect.connecting with {lobby}: a name the host typed is player data and never translated; while the host's lobby name is the default, {lobby} = tr("lobby.default_name") with the host's name, as on s4.
      - **Elapsed** `Label` · variation `ToyTextMutedOnLight` · size flags vertical `SIZE_SHRINK_BEGIN` · text from data (auto_translate_mode = DISABLED), sample: "0:04"
        - Note: The time since Join as m:ss, updated every second (auto_translate_mode DISABLED).
    - **Foot** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
      - **CodeRow** `HBoxContainer` · variation `ToyRowTwelve` · size flags vertical `SIZE_SHRINK_CENTER` · gaps from the variation: separation 12
        - Note: A code join only (hidden for a Direct join).
        - **Label** `Label` · variation `ToyTextMutedOnLight` · size flags vertical `SIZE_SHRINK_CENTER` · text `common.code`: en "Code" · uk "Код"
        - **Code** `PanelContainer` · variation `ToyKeyOnLight` · size flags vertical `SIZE_SHRINK_CENTER` · custom_minimum_size (42, 0) = Vector2(get_theme_constant("min_width", "ToyKeyOnLight"), 0)
          - **Text** `Label` · variation `ToyKeyText` · text from data (auto_translate_mode = DISABLED), sample: "K7Q2XR" · horizontal_alignment `CENTER`
            - Note: The code typed in the suit menu (s5 ship-code; auto_translate_mode DISABLED).
      - **Space** `Control` · size flags horizontal `SIZE_EXPAND_FILL`
        - Note: Pushes Cancel to the right edge.
      - **Cancel** `Button` · variation `ToyButtonSecondary` · text `common.cancel`: en "Cancel" · uk "Скасувати"
        - Note: The only button, so ToyButtonSecondary, as the failure's lone Back. It takes focus on open with the ring hidden: grab_focus(true) (Control.grab_focus's hide_focus, Godot 4.5+; unconfirmed for 4.7.2), so the ring shows only after an arrow or d-pad press. Esc (ui_cancel) does the same. Aborts the join and returns to the ship with the suit menu open where the join started (s5 ship-code or ship-direct), the code or address kept in its field. The traversal timeout is the game's (M6 §2.3).

## `connecting-direct`: what differs from `finding`

- **Hidden:** `Connecting/V/Foot/CodeRow`.
- **Changed** `Connecting/V/Top/Texts/Step`: text `connect.step.connecting`: en "Connecting to the host" · uk "Підключення до хоста" (was: text `connect.step.finding`: en "Finding the game" · uk "Пошук гри")
- **Changed** `Connecting/V/Top/Elapsed`: text from data (auto_translate_mode = DISABLED), sample: "0:02" (was: text from data (auto_translate_mode = DISABLED), sample: "0:04")

## `joined`: what differs from `finding`

- **Changed** `Connecting/V/Top/Texts/Step`: text `connect.step.joined`: en "Entering the lobby" · uk "Вхід у лобі" (was: text `connect.step.finding`: en "Finding the game" · uk "Пошук гри")
- **Changed** `Connecting/V/Top/Texts/Title`: text `connect.connecting` with sample {lobby} = "Olena's lobby" / "Лобі: Олена": en "Connecting to “Olena's lobby”…" · uk "Підключення до «Лобі: Олена»…" (was: text `connect.connecting_unnamed`: en "Connecting…" · uk "Підключення…")
- **Changed** `Connecting/V/Top/Elapsed`: text from data (auto_translate_mode = DISABLED), sample: "0:09" (was: text from data (auto_translate_mode = DISABLED), sample: "0:04")

## `fail-no-room`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.no_room`: en "No game has this code. Check it with the host." · uk "Гри з таким кодом немає. Перевір код у хоста." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **BackSolo** `Button` · variation `ToyButtonSecondary` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back when it is the only button (no_room, the version failures, lost, map failed, error): ToyButtonSecondary. Same action as BackGhost; the two are separate nodes because their variations differ. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).

## `fail-started`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.started`: en "The round has already started. Join when everyone is back in the lobby." · uk "Раунд уже почався. Приєднуйся, коли всі повернуться в лобі." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.retry`: en "Try again" · uk "Спробувати ще"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `fail-version`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.version`: en "The host has another version of the game. You need the same one." · uk "У хоста інша версія гри. Потрібна така сама." · autowrap_mode `AUTOWRAP_WORD_SMART`
        - **Versions** `VBoxContainer` · variation `ToyColumnFour` · gaps from the variation: separation 4
          - Note: fail-version only, and only when the game can name the versions (protocol and content from JoinProgress.found_detail); hidden when unknown.
          - **Host** `Label` · variation `ToyTextOnLight` · text `connect.fail.version_host` with sample {version} = "0.5 (a1b2c3)": en "Host: 0.5 (a1b2c3)" · uk "Хост: 0.5 (a1b2c3)"
          - **Own** `Label` · variation `ToyTextOnLight` · text `connect.fail.version_own` with sample {version} = "0.4 (9f8e7d)": en "You: 0.4 (9f8e7d)" · uk "Ти: 0.4 (9f8e7d)"
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **BackSolo** `Button` · variation `ToyButtonSecondary` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back when it is the only button (no_room, the version failures, lost, map failed, error): ToyButtonSecondary. Same action as BackGhost; the two are separate nodes because their variations differ. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).

## `fail-full`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.full`: en "The lobby is full." · uk "Лобі заповнене." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.retry`: en "Try again" · uk "Спробувати ще"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `fail-service`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.service`: en "The code service isn't answering. Join directly with the host's address." · uk "Сервіс кодів не відповідає. Приєднайся напряму за адресою хоста." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.direct`: en "Join directly" · uk "Приєднатися напряму"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `fail-unreachable`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.unreachable`: en "No link to the host. If the lobby has room, ask the host for an address and join directly." · uk "Немає звʼязку з хостом. Якщо в лобі є місце, попроси в хоста адресу й приєднайся напряму." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.direct`: en "Join directly" · uk "Приєднатися напряму"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `fail-no-answer`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.fail.title`: en "Couldn't connect" · uk "Не вдалося підключитися" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.fail.body`: en "The host isn't answering. Check the address and the network." · uk "Хост не відповідає. Перевір адресу й мережу." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.retry`: en "Try again" · uk "Спробувати ще"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `lost`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.lost.title`: en "Connection lost" · uk "Звʼязок втрачено" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.lost.body`: en "The session was closed, or the network dropped." · uk "Сесію закрито або обірвалася мережа." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **BackSolo** `Button` · variation `ToyButtonSecondary` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back when it is the only button (no_room, the version failures, lost, map failed, error): ToyButtonSecondary. Same action as BackGhost; the two are separate nodes because their variations differ. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).

## `map-failed`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.map_fail.title`: en "The map didn't load" · uk "Мапа не завантажилася" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.map_fail.body`: en "The round goes on without you." · uk "Раунд іде без тебе." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **BackSolo** `Button` · variation `ToyButtonSecondary` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back when it is the only button (no_room, the version failures, lost, map failed, error): ToyButtonSecondary. Same action as BackGhost; the two are separate nodes because their variations differ. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).

## `error`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.error.title`: en "The session stopped" · uk "Сесію зупинено" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.error.body`: en "The game ran into an error. The details are in the log." · uk "У грі сталася помилка. Подробиці — в журналі." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **BackSolo** `Button` · variation `ToyButtonSecondary` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back when it is the only button (no_room, the version failures, lost, map failed, error): ToyButtonSecondary. Same action as BackGhost; the two are separate nodes because their variations differ. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).

## `host-failed`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Failure** `PanelContainer` · variation `ToyPanelDialog` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (1080, 0)
    - Note: One quiet tile for every failure: what happened, then one action and Back at the left. The texts come from the EndReasons id (the table in the spec, s3).
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Texts** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyTitleOnLight` · custom_minimum_size (996, 0) · text `connect.host_fail.title`: en "Couldn't start the game" · uk "Не вдалося створити гру" · autowrap_mode `AUTOWRAP_WORD_SMART`
          - Note: Join failures share connect.fail.title; a session that ended or a host that could not start has its own title.
        - **Body** `Label` · variation `ToyTextMutedOnLight` · custom_minimum_size (996, 0) · text `connect.error.body`: en "The game ran into an error. The details are in the log." · uk "У грі сталася помилка. Подробиці — в журналі." · autowrap_mode `AUTOWRAP_WORD_SMART`
      - **Buttons** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
        - **Primary** `Button` · variation `ToyButtonPrimary` · text `connect.fail.retry`: en "Try again" · uk "Спробувати ще"
          - Note: connect.fail.retry tries the same target again (host-failed: hosts again the same way); connect.fail.direct returns to the ship with the suit menu open on Join by address (s5 ship-direct). Absent where the failure has no action. It takes focus on open with the ring hidden (grab_focus(true), as Connecting/Cancel).
        - **BackGhost** `Button` · variation `ToyButtonGhostOnLight` · text `common.back`: en "Back" · uk "Назад"
          - Note: Back beside Primary (a ghost button): returns to the ship with the suit menu open on Game (s5 ship); after a join failure the code or address stays in its field. Esc does the same.

## `load`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Loading** `PanelContainer` · variation `ToyPlate` · anchors `center`, offsets 0, 0, 0, 0 (left, top, right, bottom), grow both/both · custom_minimum_size (960, 0)
    - Note: One quiet tile in the middle: the title over this machine's progress, then the players under their own small-capitals head. Whether loading shows the aliens' flight to Earth (the lobby is their spaceship) is open: m8 §1.
    - **V** `VBoxContainer` · variation `ToyColumnThirtyTwo` · gaps from the variation: separation 32
      - **Top** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
        - **Title** `Label` · variation `ToyPlateTitle` · text `loading.title`: en "Loading the map" · uk "Завантаження мапи"
        - **Bar** `ProgressBar` · variation `ToyBarProgress` · custom_minimum_size (0, 24) · value 62 of max_value 100, show_percentage false
          - Note: This machine's load fraction.
      - **Players** `VBoxContainer` · variation `ToyColumnFour` · gaps from the variation: separation 4
        - Note: One row per player, the host first, then in join order; the own row (Row) reads player.you, the other rows the player's name (auto_translate_mode DISABLED).
        - **Head** `Label` · variation `ToyKicker` · text `lobby.players`: en "Players" · uk "Гравці"
          - Note: The players' head (the lobby's word); the game sets uppercase = true.
        - **HostRow** `PanelContainer` · variation `ToySettingRow`
          - Note: A hairline row (the target's settings rows): the name at the left, the state at the right.
          - **H** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
            - **Name** `Label` · variation `ToySettingRowText` · size flags horizontal `SIZE_EXPAND_FILL` · text from data (auto_translate_mode = DISABLED), sample: "Olena" / "Олена" · clip_text true · text_overrun_behavior `OVERRUN_TRIM_ELLIPSIS`
            - **State** `Label` · variation `ToySettingRowText` · text `loading.player_ready`: en "Ready" · uk "Готово"
        - **Row** `PanelContainer` · variation `ToySettingRow`
          - **H** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
            - **Name** `Label` · variation `ToySettingRowText` · size flags horizontal `SIZE_EXPAND_FILL` · text `player.you`: en "You" · uk "Ти" · clip_text true · text_overrun_behavior `OVERRUN_TRIM_ELLIPSIS`
            - **State** `Label` · variation `ToySettingRowValue` · text `loading.player_loading`: en "Loading…" · uk "Завантаження…"
              - Note: loading.player_loading in ToySettingRowValue (dim) while the player loads; loading.player_ready in ToySettingRowText once loaded.
        - **OtherRow** `PanelContainer` · variation `ToySettingRow`
          - **H** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
            - **Name** `Label` · variation `ToySettingRowText` · size flags horizontal `SIZE_EXPAND_FILL` · text from data (auto_translate_mode = DISABLED), sample: "Taras" / "Тарас" · clip_text true · text_overrun_behavior `OVERRUN_TRIM_ELLIPSIS`
            - **State** `Label` · variation `ToySettingRowValue` · text `loading.player_loading`: en "Loading…" · uk "Завантаження…"
  - **Tip** `PanelContainer` · variation `ToyPlate` · anchors `center_bottom`, offsets 0, -132, 0, -132 (left, top, right, bottom), grow both/both
    - Note: One quiet line in its own tile at the bottom centre, hugging the text.
    - **Text** `Label` · variation `ToyPlateTextMuted` · text `tip.neighbours`: en "The neighbours are light sleepers." · uk "Сусіди сплять чутко." · horizontal_alignment `CENTER`
      - Note: One random tip.* key per loading (tip.neighbours, tip.two_hands).

## `load-card`: what differs from `finding`

- **Hidden:** `Connecting`.
- **Shown:**
  - **Head** `PanelContainer` · variation `ToyPlate` · anchors `center_top`, offsets 0, 96, 0, 96 (left, top, right, bottom), grow both/end · custom_minimum_size (1440, 0)
    - Note: As Loading's top, a quiet tile over the card: the title over the progress. As wide as the card (its 1384 px of frames and its margins).
    - **V** `VBoxContainer` · variation `ToyColumnTwelve` · gaps from the variation: separation 12
      - **Title** `Label` · variation `ToyPlateTitle` · text `loading.title`: en "Loading the map" · uk "Завантаження мапи"
      - **Bar** `ProgressBar` · variation `ToyBarProgress` · custom_minimum_size (0, 24) · value 62 of max_value 100, show_percentage false
  - **Card** `PanelContainer` · variation `ToyPanelHowto` · anchors `center`, offsets 0, 39, 0, 39 (left, top, right, bottom), grow both/both
    - Note: The how-to card (P8) of a task type in this round that the player has not completed: at most twice per type and never after its first completion (user:// counters, #254). Content data per task type; here Cooking, one of the MVP's five, with PLACEHOLDER art (see Frames). No line says the task is new. A card has as many frames as its task needs (Cooking has seven, 352 px art each); the card shows three and a half of them and its frames scroll sideways inside it (Scroll).
    - **V** `VBoxContainer` · variation `ToyColumnTwentyFour` · gaps from the variation: separation 24
      - **Head** `VBoxContainer` · variation `ToyColumnEight` · gaps from the variation: separation 8
        - Note: The card's head as a tile head: howto.label in small capitals over the task's name.
        - **Note** `Label` · variation `ToyKicker` · text `howto.label`: en "How to" · uk "Як робити"
          - Note: The game sets uppercase = true.
        - **Title** `Label` · variation `ToyTitleOnLight` · text `task.cooking`: en "Cooking" · uk "Готування"
      - **Scroll** `ScrollContainer` · custom_minimum_size (1384, 0) · scrolls sideways: horizontal_scroll_mode `SCROLL_MODE_SHOW_NEVER` (no bar drawn), vertical_scroll_mode `SCROLL_MODE_DISABLED`; the child keeps its minimum width, the container is as tall as the child and as wide as its custom_minimum_size
        - Note: The frames scroll sideways when they do not fit (the engineer, 2026-10-22): a card holds as many frames as its task needs. No bar is drawn (SCROLL_MODE_SHOW_NEVER) until the pack has a sideways bar; the frame cut at the card's edge shows there is more. The wheel scrolls it sideways while vertical scrolling is disabled, a drag on a touch screen too (unconfirmed for Godot 4.7.2: check ScrollContainer's wheel handling); follow_focus true. The view shows three and a half frames (1384 px), so the cut frame says the card goes on.
        - **Frames** `HBoxContainer` · variation `ToyRowSixteen` · gaps from the variation: separation 16
          - **Frame1** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-meaning-1` (dist/pack/cards/delivery-meaning-1.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
              - Note: PLACEHOLDER art: seven own-work Delivery frames (dist/pack/cards/delivery-meaning-1..3, delivery-1..3 and delivery-meaning-4, 640x480, transparent) stand in for the Cooking card's seven frames, which the engineer named every card's placeholder (2026-10-22). Those frames are generated art kept in the art track (prime-game-art#272) and this repo's licence list does not cover generated art yet, so the game takes them from the art track's pack. expand_mode IGNORE_352x264 here and in s8, 272x204 in s5's Guide, stretch_mode KEEP_ASPECT_CENTERED; SIZE here; the same card in s3, s5 and s8. The cards are wordless: a frame holds only its art, no caption.
          - **Frame2** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-meaning-2` (dist/pack/cards/delivery-meaning-2.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
          - **Frame3** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-meaning-3` (dist/pack/cards/delivery-meaning-3.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
          - **Frame4** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-1` (dist/pack/cards/delivery-1.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
          - **Frame5** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-2` (dist/pack/cards/delivery-2.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
          - **Frame6** `PanelContainer` · variation `ToyHowtoFrame`
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-3` (dist/pack/cards/delivery-3.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)
          - **Frame7** `PanelContainer` · variation `ToyHowtoFrameDone`
            - Note: The frame that shows the finish.
            - **Art** `TextureRect` · custom_minimum_size (352, 264) · texture `card/delivery-meaning-4` (dist/pack/cards/delivery-meaning-4.png, own work), expand_mode `EXPAND_IGNORE_SIZE`, stretch_mode `STRETCH_KEEP_ASPECT_CENTERED` · not tinted (drawn in its own colours)

## Notes

- The review page emulates Godot's containers with CSS grid (expanding children share the free space by stretch ratio, never below their minimum size), so a pixel or two may differ from Godot.
- Size constants: a variation's `width`, `height`, `min_width`, `wide_width` and `wide_min_width` theme constants are read by code into `custom_minimum_size`, as the node lines give them. A Panel or PanelContainer takes no size from them on its own: an anchored Panel at offsets 0 is 0×0, a slot shrinks to its text.
- Size constants that follow the text size: `min_width` 42 (50 in the pack's `modes.textSize.large`) of ToyKeyOnLight. The large-text theme is swapped in while a screen is open, so code that sets custom_minimum_size from such a constant sets it again on `NOTIFICATION_THEME_CHANGED`.
- Card art: the how-to frames draw the pack's PNGs, `dist/pack/cards/delivery-1.png`, `dist/pack/cards/delivery-2.png`, `dist/pack/cards/delivery-3.png`, `dist/pack/cards/delivery-meaning-1.png`, `dist/pack/cards/delivery-meaning-2.png`, `dist/pack/cards/delivery-meaning-3.png`, `dist/pack/cards/delivery-meaning-4.png` (640x480, transparent, own work; rendered from `pages/card-art/round-2/clean-sketch/`, `pages/card-art/round-3/a/` by `tools/card-art/render.js`), in their own colours, never tinted. They are drawn smaller than their size (up to 352x264 px here), so import them as Texture2D with `compress/mode` Lossless and `mipmaps/generate` on.
- Boxes and grids take their gaps only from their spacing variation (ToyColumn…, ToyRow…, ToyGrid…), and a ScrollContainer the gap to its bar from ToyScroll; a box without one has a single child. No `theme_override_constants`: the theme test forbids them.

## Keys

- **Drawn** (35): `common.back`, `common.cancel`, `common.code`, `connect.connecting`, `connect.connecting_unnamed`, `connect.error.body`, `connect.error.title`, `connect.fail.body`, `connect.fail.direct`, `connect.fail.full`, `connect.fail.no_room`, `connect.fail.retry`, `connect.fail.service`, `connect.fail.started`, `connect.fail.title`, `connect.fail.unreachable`, `connect.fail.version`, `connect.fail.version_host`, `connect.fail.version_own`, `connect.host_fail.title`, `connect.lost.body`, `connect.lost.title`, `connect.map_fail.body`, `connect.map_fail.title`, `connect.step.connecting`, `connect.step.finding`, `connect.step.joined`, `howto.label`, `loading.player_loading`, `loading.player_ready`, `loading.title`, `lobby.players`, `player.you`, `task.cooking`, `tip.neighbours`.
- **Named only in the notes** (wire them too): `lobby.default_name`, `tip.two_hands`.

## Layers and input (every screen)

| CanvasLayer | What |
|---|---|
| 1 | Name plates in the world (s4, s7) |
| 2 | HUD: the round HUD (s7), downed and the dead's room (s9), the lobby HUD (s4), the tutorial's lesson plates (s1) |
| 3 | Map and tasks (s8), with its how-to card |
| 4 | Esc menu (s5): the side panel and its open page (no dim) |
| 5 | The Esc menu's confirm dialog |
| 6 | Black screens: connecting and loading (s3), pre game (s6), post game (s10) |

- The game boots straight into the ship (the lobby, s4); the suit menu (s5) hosts, joins and holds Settings.
- The mutation workbench (s11) is on no CanvasLayer: it is a SubViewport drawn on the machine in the world, under the HUD.
- Esc closes the topmost open overlay first (a how-to card, then the map; in the Esc menu its confirm dialog, then the menu) and opens the Esc menu only when nothing else is open. M is ignored while the Esc menu is open.

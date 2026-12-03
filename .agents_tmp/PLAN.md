# 1. OBJECTIVE

После отката на `d3aac2ac` превратить `Dopamine-roothide` в **kernel external**:

- удалить всё, что относится к входу в джейлбрейк, jailbreak-сессии, bootstrap, launchd/jbserver, roothide и userspace-reboot;
- сохранить рабочий слой получения kernel R/W (XPF + ClearSword/Titan PPL для iOS 15–17, DarkSword/DSWUnity-путь для iOS 17–26);
- добавить/довести kernel-level получение `proc`/`task` для подключённого процесса и чтение/запись именно в память этого task через kernel R/W;
- сохранить обнуление счётчиков `extmod`;
- оставить только один kernel-эксплойт из `dopamine-roothide` — DarkSword или ClearSword — для iOS 15.0–17.0; PAC/PPL-обходы (`badRecovery`, `dmaFail`, `Titan`, `momentarius`) оставить как есть;
- поддержку iOS 17.0–18.7.1 и 26.0–26.0.1 взять из `dswunity-15-26` (кроме отдельных 18.7);
- сохранить прежний процесс подключения к процессу;
- получить собираемое приложение без jailbreak-состояния и лишнего мусора.

# 2. CONTEXT SUMMARY

**База и ветки:**

| Ref | SHA | Что это |
|---|---|---|
| `Stable` | `d3aac2ac86aa1929eda5e95be4b2883cd8d3a7ec` | Последний коммит перед DSWUnity (`hud: export DOKRWLog as C symbol`). Содержит `ff:` kernel R/W/ESP и `hud:`. |
| `dswunity-15-26` | `b1e08ba2c41b5b595a0ccaf8f1d62ef5ccfe2da1` | DSWUnity-линия; создана из `d3aac2ac`, первый коммит `2c9fe8cc` «import DSWUnity external overlay». |
| `main` | `7c15229...` | Текущий checkout; содержит `Application/External/DSWUnity` (скелет) → не чистая база. |
| `origin/Stable` | `00d714f4...` | Удалённый Stable сильно старше локального; локальные коммиты не запушены. |

**Текущий jailbreak-пайплайн (upstream), который надо разобрать:**

```
DOMainViewController.startJailbreak
  -> DOJailbreaker.runWithError:didRemoveJailbreak:showLogs:
       gatherSystemInformation        (XPF, kernelcache, SPTM/TXM)
       doExploitation                 (Kernel -> PAC -> PPL)
       buildPhysRWPrimitive           (physrw_pte / physrw)
       cleanUpExploits
       elevatePrivileges              (uid/gid 0, unsandbox, CS_PLATFORM_BINARY, roothide check)
       showNonDefaultSystemApps
       ensureDevModeEnabled
       ensureJailbreakRootExists
       prepareBootstrap / updateBootLogo
       loadBasebinTrustcache
       injectLaunchdHook              (boomerang + jbctl + opainject + launchdhook)
       setJailbroken:YES
       basebin_generate / ensure_dyld_trustcache / exec_set_patch
       finalizeBootstrapIfNeeded
       setIDownloadEnabled
       cleanUpPostExploitation
  -> finalize -> rebootUserspace
```

**Что уже есть в целевой линии `Stable@d3aac2ac` (проверить на checkout):**
- `DOJailbreaker` с `obtainKernelRW` / `obtainKernelRWInProcess`, `gatherSystemInformation`, `buildPhysRWPrimitive`, `cleanUpExploits`.
- `DOFreeFireBridge` с `kernelTaskForPid:`, чтением/записью памяти target-процесса и обнулением `extmod`.
- Фиксы: 16K page-table geometry (11-bit L1/L2 маски), PAC-strip на A13+ iOS 16, пин `task.ref_count` на `task+0x10`, `proc_vreadbuf`/`proc_vwritebuf`.
- Кнопка «Get Kernel R/W» в `DOMainViewController`, снятый reboot-gate.
- Ограничения из HANDOFF: не затенять `xpf_start_with_kernel_path`; не возвращать helper-процесс; не использовать `gPrimitives`/`g_ctx` между перезапусками процесса.

**Матрица `dopamine-roothide` (из `Exploits/*/Info.plist`):**

| Exploit | Type | iOS range | Устройства / include-exclude |
|---|---|---|---|
| kfd physpuppet | Kernel | 15.0–15.7.3, 16.0–16.3.1 | все |
| kfd landa | Kernel | 15.0–15.8.6, 16.0–16.6.1 | все |
| kfd smith | Kernel | 15.0–15.7.6, 16.0–16.5 | include `20G5026e` |
| multicast_bytecopy | Kernel | 15.0–15.1.1 | exclude A8/A9/iPad13,6/7/10/11; include `19C5026i` |
| weightBufs | Kernel | 15.2–15.5 | arm64e only |
| palera1n | Kernel | 15.0–18.999 | arm64 (checkm8) |
| badRecovery | PAC | 15.0–15.4.1 | include `19F5047e`, `19F5057e`, `19F5062g` |
| dmaFail | PPL | 15.0–16.5.1 | exclude A15/A16 + `20F75`; include `20G5026e`, `20G5037d`, `20G5047d`, `20G5058d` |
| Titan | PPL | 16.1–17.3.1 | A14–A17; include `21E5184i`, `21E5184k`, `21E5195e`, `21E5200d` |
| momentarius | PPL | 15.0–26.0.1 | A12/A13; include `23B5044l`, `23B5059e`, `23B5064e` |
| ClearSword | Kernel | 15.0–18.7.1, 19.0–26.0.1 | include `23B5044l`, `23B5059e`, `23B5064e` |
| DarkSword | Kernel | 15.0–18.7.1, 19.0–26.0.1 | include `23B5044l`, `23B5059e`, `23B5064e` |

**Решение по kernel-эксплойтам:** оставить один — `DarkSword` (рекомендация: он же используется в DSWUnity-пути, один backend на 15–26) или `ClearSword` (выше приоритет в текущем Dopamine). Удалить `kfd`, `multicast_bytecopy`, `weightBufs`, `palera1n`. PAC/PPL-обходы (`badRecovery`, `dmaFail`, `Titan`, `momentarius`) не трогать.

**Что нужно получить из `dswunity-15-26`:**
- точные диапазоны и исключения для iOS 17.0–18.7.1 и 26.0–26.0.1;
- список «некоторых 18.7», которые надо исключить;
- DarkSword-first цепочку и минимальную glue-логику для 17+;
- не переносить весь overlay `Application/External/DSWUnity` и Cofi; только матрицу и необходимую backend-логику.

**Ограничения:**
- iOS-сборка только на macOS GitHub runner (`.github/workflows/main.yml`); Linux-хост не заменяет.
- Shallow clone; сабмодули `BaseBin/ChOma`, `BaseBin/XPF`, `BaseBin/_external/modules/litehook`, `BaseBin/opainject`.
- `.p12`/секреты не трогать; лицензии upstream сохранять.
- Пушить только с явного разрешения пользователя.

**Требует подтверждения (зафиксировать до кодирования):**
1. Какой один kernel-эксплойт оставить: `DarkSword` или `ClearSword`.
2. Граница на 17.0: кто выигрывает в точке 17.0 — Dopamine или DSWUnity.
3. Точный список исключений 18.7 из DSWUnity.
4. Оставляем ли beta-build include-списки (`23B50xx`, `21E51xx`, `20G50xx`, `19F50xx`).
5. Имя приложения/bundle id: оставить `FFKRW` / `com.ffkrw.FFKRW` или другое.
6. Что значит «Архивы Z»: архив исходников DSWUnity, который надо сохранить/подключить, или другой набор архивов.

# 3. APPROACH OVERVIEW

1. **Сначала baseline, потом рефакторинг.** Новая ветка от `d3aac2ac`; `Stable` и `dswunity-15-26` не трогаем.
2. **Не переписывать exploit/primitive-слой.** `libjailbreak`, XPF, выбранный kernel-эксплойт (`DarkSword` или `ClearSword`), PAC/PPL-обходы и physrw остаются; меняем жизненный цикл приложения и доступ к target-процессу.
3. **Сначала инвентаризация keep/remove.** Каждый класс/файл/ресурс помечается как kernel R/W, exploit, jailbreak-session, UI или мусор. Это защищает от случайного удаления нужного primitive.
4. **Матрица — данные, а не код.** Оставляем один kernel-эксплойт (`DarkSword` или `ClearSword`) и все PAC/PPL-обходы; для 17.0–18.7.1 и 26.0–26.0.1 переносим матрицу и минимальную glue-логику из DSWUnity.
5. **Проверка на устройстве — отдельный гейт.** Сборка на CI не считается доказательством runtime-корректности; kernel R/W, task attach, extmod и отсутствие panic проверяются на iPhone.

# 4. IMPLEMENTATION STEPS

### Шаг 1. Зафиксировать baseline и создать рабочую ветку
- **Goal:** рабочая линия ровно из состояния до DSWUnity, без потери локальных коммитов.
- **Method:** `git status`, `git branch -vv`, `git log --oneline --graph --all -40`, `git ls-remote origin`. Создать backup-теги `backup/stable-d3aac2ac` и `backup/dswunity-b1e08ba`. Затем `git switch -c kernel-external d3aac2ac86aa1929eda5e95be4b2883cd8d3a7ec`; при необходимости `git fetch --unshallow`/`--deepen=<n>`; `git submodule update --init --recursive`.
- **Reference:** `.git/logs/refs/heads/dswunity-15-26` (строки 1–2), `Stable`.

### Шаг 2. Инструменты и pinned-источники
- **Goal:** агент должен работать по проверенным источникам, а не по памяти.
- **Method:** установить `ipsw` skill (`https://github.com/blacktop/ipsw-skill`) и `ipsw` CLI (`https://github.com/blacktop/ipsw`); проверить `ipsw version`, `gh auth status`. Создать `research/SOURCES.lock` (repo, URL, commit/tag, дата, лицензия) и `research/vendor/` в `.gitignore`. Запинить: XNU (тег по kernelcache тестового устройства, не угадывать), Dopamine, roothide/Dopamine-roothide (`9617d75` и `d3aac2ac`), ElleKit, Theos, libroot, Procursus. Apple Platform Security/ARM ARM/LLDB — только ссылки.
- **Reference:** `docs/TOOLS_AND_SKILLS.md`, `research/SOURCES.lock`.

### Шаг 3. Инвентаризация целевого дерева
- **Goal:** точная карта «оставить / удалить / переписать».
- **Method:** прочитать `Application/Dopamine/Jailbreak/DOJailbreaker.m`, `DOEnvironmentManager.h/.m`, `DOBootstrapper.h/.m`, `DOPreferenceManager.h/.m`, `Application/Dopamine/UI/DOMainViewController.m`, `Application/Dopamine/UI/DOUIManager.m`, `Application/Dopamine.xcodeproj/project.pbxproj`. Выполнить `grep -rn "JBROOT_PATH\|jailbreakd\|launchdhook\|jbserver\|boomerang\|opainject\|jbctl\|bootstrap\|setJailbroken\|rebootUserspace\|roothide\|idownload\|tweakInjection" Application BaseBin Packages`. Записать таблицу keep/remove в `research/REFACTOR_INVENTORY.md`.
- **Reference:** перечисленные файлы; `HANDOFF.md`.

### Шаг 4. Вырезать jailbreak-сессию и мусор
- **Goal:** приложение больше не входит в джейлбрейк, не грузит bootstrap/launchd/jbserver и не требует reboot.
- **Method:**
  - `DOJailbreaker.m`: оставить `gatherSystemInformation`, `doExploitation`, `buildPhysRWPrimitive`, `cleanUpExploits`, `contiguousMappingWorkaroundNeeded`/`applyContiguousMappingWorkaround`; удалить `elevatePrivileges`, `showNonDefaultSystemApps`, `ensureDevModeEnabled`, `loadBasebinTrustcache`, `injectLaunchdHook`, `ensureNoDuplicateApps`, `removeJailbreak`, `finalizeBootstrapIfNeeded`, `cleanUpPostExploitation`, `runWithError:...`, `finalize`, все `JBROOT_PATH`/`jbctl`/`opainject`/`launchdhook`/`boomerang`/`trustcache`/`basebin_generate`/`exec_set_patch`/`setBasebinDependency`/`setIDownloadEnabled` вызовы.
  - `DOMainViewController.m`: убрать jailbreak-кнопку, respring/reboot-userspace, update UI, package manager UI, настройки твиков/JIT/idownload; оставить минимальный экран: статус, «Get Kernel R/W», выбор процесса, connect, read/write, логи.
  - `DOEnvironmentManager`: оставить `systemVersion`, `isArm64e`, `isSPTM`, `isPACBypassRequired`, `isPPLBypassRequired`, `accessibleKernelPath`, `accessibleSPTMPath`, `accessibleTXMPath`, `activePrebootPath` (нужен для kernelcache), `isSupported` (переписать под merged matrix), `appVersion`; удалить `isJailbroken`, `isBootstrapped`, `jailbrokenVersion*`, `setJailbroken`, `runUnsandboxed`, `runAsRoot`, `spawnJbctlAsRootWithArgs`, `respring`, `rebootUserspace`, `rebuildIconCache`, `refreshJailbreakApps`, `reboot`, `changeMobilePassword`, `updateEnvironment`, `updateJailbreakFromTIPA`, `isTweakInjectionEnabled`, `setTweakInjectionEnabled`, `isIDownloadEnabled`, `setIDownloadEnabled`, `setIDownloadLoaded`, `prepareBootstrap`, `finalizeBootstrap`, `deleteBootstrap`, `reinstallPackageManagers`, `updateBootLogo`, `locateJailbreakRoot`, `ensureJailbreakRootExists`.
  - `DOBootstrapper.*`: удалить из target и из дерева, если не используется.
  - `DOPreferenceManager`: оставить только prefs выбора exploit (если нужны); удалить jailbreak-настройки.
  - Xcode project: убрать ссылки на `jailbreakd`, `launchdhook`, `systemhook`, `dyldhook`, `roothidehooks`, `libroothider`, `boomerang`, `forkfix`, `jbctl`, `opainject`, `hookd`, `idownloadd`, `DOBootstrapper`, package manager UI; убрать ресурсы `sileo.deb`, `zebra.deb`, `roothideapp.deb`, `bootstrap_*.tar.zst`, `launchctl_*.deb`, `libkrw-*.deb`, `libroot.deb`.
  - Оставить: `libjailbreak`, XPF, ChOma, exploit frameworks, `libgrabkernel2`, `DOUIManager` log capture, лицензии/credits.
- **Reference:** `DOJailbreaker.m`, `DOMainViewController.m`, `DOEnvironmentManager.m`, `project.pbxproj`, `Application/Dopamine/Resources/`.

### Шаг 5. Kernel external core: proc/task + target R/W + extmod
- **Goal:** по подключённому pid получить `proc` и `task` через kernel R/W и читать/писать память именно этого task.
- **Method:**
  - `proc = proc_find(pid)` (libjailbreak) или ручной обход `gSystemInfo.kernelConstant.procList`/`proc.list_next` + `proc.pid`.
  - `task = kread_ptr(proc + koffsetof(proc, task))`; пин `task->ref_count` на `task+0x10` до `proc_rele`; не уменьшать; при смене pid — re-attach.
  - Чтение/запись: `proc_vreadbuf(proc, uaddr, buf, size)` / `proc_vwritebuf`; fallback — `task->map` + `pmap`-трансляция через `kreadbuf`/`kwritebuf`.
  - Сохранить текущий connect-flow (`DOFreeFireBridge`/`DOJailbreaker` API и UI выбора процесса); менять только внутреннюю реализацию поиска task/чтения/записи.
  - Обнуление `extmod`: найти поле статистики target-task через runtime-скан/`koffsetof`, обнулить счётчики после attach; не хардкодить неизвестный offset.
  - Не регрессировать фиксы: 16K page-table (11-bit L1/L2 маски), PAC-strip на A13+ iOS 16, `proc_vreadbuf`/`proc_vwritebuf`, пин refcount.
- **Reference:** `DOFreeFireBridge.m`, `DOJailbreaker.m`, `libjailbreak/primitives.h`, `HANDOFF.md`, память проекта.

### Шаг 6. Собрать единую матрицу поддержки
- **Goal:** iOS 15.0–17.0 (Dopamine, один kernel-эксплойт) + iOS 17.0–18.7.1 и 26.0–26.0.1 (DSWUnity).
- **Method:**
  - **Dopamine-часть (15.0–17.0):** оставить один kernel-эксплойт — `DarkSword` или `ClearSword`; удалить `kfd`, `multicast_bytecopy`, `weightBufs`, `palera1n`. PAC/PPL-обходы (`badRecovery`, `dmaFail`, `Titan`, `momentarius`) оставить без изменений. Обрезать `DPSupportedRanges` выбранного kernel-эксплойта и `Titan`/`momentarius` до 17.0; сохранить `DPSupportInclude`/`DPSupportExclude`.
  - **DSWUnity-часть (17.0–18.7.1 и 26.0–26.0.1):** `git worktree add /tmp/dswunity dswunity-15-26` (read-only) или `git archive`; прочитать `Application/External/DSWUnity/**/Info.plist` и version-gating; выписать точные диапазоны, исключения 18.7 и DarkSword-first glue в `research/COMPAT_MATRIX_DSWUNITY.md`; перенести в чистую ветку только матрицу и минимальную backend-логику, не весь overlay. Если «Архивы Z» — это исходники/архивы DSWUnity, сохранить их в `research/vendor/dswunity-Z/` и зафиксировать SHA в `SOURCES.lock`.
  - **Стык:** определить precedence в точке 17.0 (Dopamine или DSWUnity) и зафиксировать в `research/COMPAT_MATRIX.md`.
  - Переписать `DOEnvironmentManager.isSupported` и `DOExploit.isSupported` под merged matrix; `versionSupportString` — под новый диапазон.
- **Reference:** `Application/Dopamine/Exploits/*/Info.plist`, `DOExploit.m`, `DOExploitManager.m`, `DOEnvironmentManager.m`, `dswunity-15-26`.

### Шаг 7. Минимальный UI, переименование, финальная чистка
- **Goal:** приложение выглядит и ведёт себя как kernel external, без Dopamine/jailbreak.
- **Method:** оставить экран: статус, «Get Kernel R/W», список/выбор процесса, connect, read/write, логи, лицензии. Убрать Dopamine-брендинг, настройки, package manager, update, bootlogo. Переименовать user-visible строки и bundle id (по умолчанию `FFKRW` / `com.ffkrw.FFKRW`), не трогая exploit-код. Удалить неиспользуемые localization/assets/resources.
- **Reference:** `DOMainViewController.m`, `DOUIManager.m`, `Info.plist`, `Localizable.strings`, `project.pbxproj`.

### Шаг 8. Сборка на CI
- **Goal:** подтвердить, что чистый kernel external собирается.
- **Method:** `gh run list --limit 50 --json databaseId,headSha,headBranch,conclusion`; найти/запустить run для новой ветки. Пуш и `gh workflow run main.yml --ref <branch>` — только после явного разрешения пользователя. Дождаться `BUILD SUCCEEDED`, скачать `.ipa`/`.tipa`.
- **Reference:** `.github/workflows/main.yml`, `BUILD.md`.

### Шаг 9. Проверка на устройстве
- **Goal:** доказать runtime-корректность, а не только компиляцию.
- **Method:** на iPhone13,2 iOS 16.6 (20G75): запуск → «Get Kernel R/W» → подключение к процессу → чтение/запись известного значения → `extmod` обнулён → нет panic → force-quit/reopen → повторный attach. При наличии устройства iOS 17–26 — проверить DSWUnity-часть и исключения 18.7. Записать `FFKRW.log`/`.ips` в `evidence/`.
- **Reference:** `HANDOFF.md` test checklist, `evidence/`.

### Шаг 10. Обновить документацию и остановиться
- **Goal:** зафиксировать результат и ограничения.
- **Method:** обновить `research/REFACTOR_INVENTORY.md`, `research/COMPAT_MATRIX.md`, `research/GATE_REPORT.md`, а также существующие `docs/REPOSITORY_INVENTORY.md`, `docs/ARCHITECTURE_OVERVIEW.md`, `docs/DEPENDENCIES.md`, `docs/HISTORY_AND_DECISIONS.md`, `docs/BUILD_PIPELINE.md`, `docs/TOOLS_AND_SKILLS.md`, `docs/ATTEMPTS.md`, `docs/FINAL_VERIFICATION.md`. Записать, что осталось `UNKNOWN` и какие устройства не проверены.
- **Reference:** `AGENTS.md` (eight status documents).

# 5. TESTING AND VALIDATION

**Baseline:**
- `git merge-base --is-ancestor d3aac2ac HEAD` успешен; `git rev-parse HEAD` — ожидаемый commit.
- `git ls-tree -r --name-only HEAD | grep -iE 'dswunity|cofi|darksword-first'` — пусто.
- `git submodule status` — 4 сабмодуля на записанных SHA.
- `git status` — чисто; evidence не коммитится.

**Статическая чистота:**
- `grep -rn "JBROOT_PATH\|jailbreakd\|launchdhook\|jbserver\|boomerang\|opainject\|jbctl\|bootstrap\|setJailbroken\|rebootUserspace\|roothide\|idownload"` по app-исходникам — пусто (кроме docs/legacy).
- В `project.pbxproj` нет ссылок на удалённые jailbreak-компоненты и ресурсы.
- В `Application/Dopamine/Resources/` нет `sileo.deb`, `zebra.deb`, `roothideapp.deb`, `bootstrap_*.tar.zst`, `launchctl_*.deb`, `libkrw-*.deb`, `libroot.deb`.

**Сборка:**
- CI run — `success`; в логе `BUILD SUCCEEDED`; артефакты `.ipa` и `.tipa` есть.

**Kernel R/W и target:**
- «Get Kernel R/W» завершается успешно; `gPrimitives` живые в текущем процессе.
- Подключение к SpringBoard/FreeFire: `proc`/`task` найдены, refcount запинен.
- Чтение известного kernel-значения и известного user-адреса target-процесса совпадает с ожидаемым.
- Запись в target-процесс видна в target (проверка через чтение обратно).
- `extmod` счётчики target-task обнулены.
- Нет panic; нет IOSurface panic; helper-процесс не запускается.
- Force-quit → reopen → повторный «Get Kernel R/W» и attach работают.

**Матрица:**
- Для каждого поддерживаемого iOS/device пара выбирается ожидаемый exploit (15.0–17.0 — Dopamine-часть с одним kernel-эксплойтом; 17.0–18.7.1 и 26.0–26.0.1 — DSWUnity-часть).
- Неподдерживаемые пары показывают «Unsupported» и не запускают exploit.
- Исключения 18.7 из DSWUnity соблюдаются.
- `versionSupportString` соответствует фактической матрице.

**Лицензии и секреты:**
- Лицензии upstream сохранены; `.p12`, ключи и секреты не скопированы.
- В `research/SOURCES.lock` у каждого источника есть commit/tag, дата и лицензия.

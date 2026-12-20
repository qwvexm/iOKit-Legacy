# iOKit-Legacy

- **Универсальный инструмент для [восстановления/даунгрейда](https://github.com/qwvexm/iOKit-Legacy/wiki/Restore-Downgrade), [сохранения SHSH-блобов](https://github.com/qwvexm/iOKit-Legacy/wiki/Saving-SHSH-blobs), [джейлбрейка](https://github.com/qwvexm/iOKit-Legacy/wiki/Jailbreaking) устаревших iOS-устройств и не только**
- Поддерживаются **Linux и macOS**
- **Инструкции читайте на вики-странице [«How to Use»](https://github.com/qwvexm/iOKit-Legacy/wiki/How-to-Use)**
- **Советы, частые вопросы и решение проблем — на вики-странице [«Troubleshooting»](https://github.com/qwvexm/iOKit-Legacy/wiki/Troubleshooting)**

## Возможности
- iOKit-Legacy поддерживает все 32-битные iOS-устройства и некоторые 64-битные (A7–A13)
    - Более новые устройства поддерживаются лишь частично и с ограниченной функциональностью (например, только сайдлоадинг и другие утилиты)
- Восстановление до подписываемых OTA-версий (iOS 8.4.1 и/или 6.1.3) на устройствах A5/A6
- Восстановление до iOS 10.3.3 (подписываемая OTA-версия) на поддерживаемых устройствах A7
- Восстановление поддерживаемых устройств до неподписываемых версий с помощью SHSH-блобов
- Восстановление до неподписываемых версий iOS с помощью блобов iOS 7 (powdersn0w)
- Восстановление поддерживаемых 32-битных устройств до неподписываемых версий iOS «без» блобов
    - Включая даунгрейд iPhone 2G, 3G, 3GS, iPhone 4 GSM и CDMA, iPod touch 1, 2, 3, iPad 1
    - «Без» взято в кавычки, потому что powdersn0w использует блобы iOS 5/7 для touch 3 и устройств A4, но они подписываются для всех и доступны каждому
    - Остальные устройства действительно работают полностью без блобов
- Привязанные (tethered) даунгрейды/восстановления до поддерживаемых версий iOS для некоторых 32-битных устройств и устройств A12/A13
- Джейлбрейк всех 32-битных iOS-устройств практически на любой версии iOS
    - Доступно для релизных версий iOS с 3.0 по 9.3.4
- [Восстановление и джейлбрейк Apple TV 2 и 3](https://github.com/qwvexm/iOKit-Legacy/wiki/Apple-TV-2-and-3)
- [Hacktivation](https://github.com/qwvexm/iOKit-Legacy/wiki/Hacktivation) для iPhone 2G, 3G, 3GS, 4 GSM (активация без действующей SIM-карты)
- Загрузка SSH Ramdisk для поддерживаемых 32-битных и 64-битных устройств
- Сохранение Onboard SHSH-блобов для поддерживаемых 32-битных и 64-битных устройств
- Сайдлоадинг IPA-файлов для поддерживаемых устройств на Linux и macOS
- Сохранение SHSH-блобов с серверов Cydia для 32-битных устройств
- Вход в режим pwned iBSS/kDFU для поддерживаемых 32-битных устройств
- Сохранение onboard SHSH-блобов для 64-битных устройств с джейлбрейком
    - Также сохраняет onboard Cryptex APTicket и seed для iOS 16+ (x8A4)
- Поддерживаются несколько способов установки [TrollStore](https://github.com/qwvexm/iOKit-Legacy/wiki/TrollStore)
- Очистка NVRAM для 32-битных устройств
- Активация устройства с помощью ideviceactivation (особенно полезна для старых версий iOS)
- Для некоторых устройств A5/A6 (iPhone 4S, 5, 5C, iPad 4, mini 1) прошивается последняя версия модема (baseband)
    - Подробности о baseband — на вики-странице [Baseband Update](https://github.com/qwvexm/iOKit-Legacy/wiki/Baseband-Update)
- Дамп и вшивание baseband в IPSW (требуется `--disable-bbupdate`)
- Дамп и вшивание записей активации в IPSW (требуется `--activation-records`)
- [Управление приложениями](https://github.com/qwvexm/iOKit-Legacy/wiki/App-Management) — установка IPA (AppSync), дамп приложений в IPA, список установленных приложений
- [Управление данными](https://github.com/qwvexm/iOKit-Legacy/wiki/Data-Management) — резервное копирование и восстановление, монтирование устройства, стирание контента и настроек
- [Прочие утилиты](https://github.com/qwvexm/iOKit-Legacy/wiki/Misc-Utilities) — сопряжение устройства, экспорт данных и информации о батарее, выключение/перезагрузка устройства и многое другое

## Поддерживаемые устройства
- [Определите своё устройство здесь](https://ipsw.me/device-finder)
- **iPhone 5C и iPad mini 3 НЕ поддерживаются для OTA-даунгрейдов**
    - Эти устройства по-прежнему поддерживают восстановление до других версий iOS с помощью SHSH-блобов, см. ниже
- Поддержка OTA-даунгрейда — в таблице ниже:

<table>
    <thead>
        <tr>
            <th>Целевая версия</th>
            <th>Поддерживаемые устройства</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>iOS 10.3.3</td>
            <td><b>Устройства A7:</b></td>
        </tr>
        <tr><td>iPhone 5S</td></tr>
        <tr><td>iPad Air 1</td></tr>
        <tr><td>iPad mini 2 (кроме iPad4,6)</td></tr>
        <tr>
            <td rowspan=6>iOS 8.4.1</td>
            <td><b>32-битные устройства:</b></td>
        </tr>
        <tr><td>iPhone 4S</td></tr>
        <tr><td>iPhone 5</td></tr>
        <tr><td>iPad 2, iPad 3, iPad 4</td></tr>
        <tr><td>iPad mini 1</td></tr>
        <tr><td>iPod touch 5</td></tr>
        <tr>
            <td rowspan=2>iOS 6.1.3</td>
            <td>iPhone 4S</td>
        </tr>
        <tr><td>iPad 2 (кроме iPad2,4)</td></tr>
    </tbody>
</table>

- Восстановление с помощью SHSH-блобов, джейлбрейк и использование SSH-рамдисков поддерживаются на следующих устройствах:
    - iPhone 2G, 3G, iPod touch 1
    - iPhone 3GS, 4, 4S, 5, 5C
    - iPad 1, 2, 3, 4, mini 1
    - iPod touch 2, 3, 4, 5
    - Apple TV 2, 3 (только джейлбрейк и SSH-рамдиск)
- Восстановление с помощью SHSH-блобов и использование SSH-рамдисков также поддерживаются на некоторых 64-битных устройствах:
    - iPhone 5S, 6, 6S, SE 2016, 7, 8, X (включая варианты Plus)
    - iPad 5, 6, 7
    - iPad Air 1, 2
    - iPad mini 2, 3, 4
    - iPod touch 6, 7
    - Версии, до которых можно восстановиться, зависят от совместимости SEP/BB
    - Хотя для устройств A9(X)/A10(X) совместимость SEP/BB больше не имеет значения благодаря [turdus merula](https://sep.lol)
- Восстановление с помощью блобов iOS 14.3–15.x и 16.6+ через futurerestore также поддерживается на этих устройствах (SSH-рамдиски не поддерживаются):
    - iPhone 8, X
    - iPad 5
    - iPad Pro 9.7/12.9 1-го поколения
- Восстановление с помощью **powdersn0w** поддерживается на следующих устройствах и в следующем диапазоне целевых версий:
    - См. вики-страницу [«powdersn0w»](https://github.com/qwvexm/iOKit-Legacy/wiki/powdersn0w)
- Восстановление с помощью **DRA v6** поддерживается на следующих устройствах и в следующем диапазоне целевых версий:
    - См. вики-страницу [«DRA v6»](https://github.com/qwvexm/iOKit-Legacy/wiki/DRA-v6)
- **Привязанное (tethered)** восстановление до любой версии поддерживается на следующих устройствах:
    - iPhone 4 (3,2 и 3,3), 4S, 5, 5C
    - iPad 2, 3, 4, mini 1
    - iPod touch 3, 4, 5
- **Привязанное (tethered)** восстановление до отдельных версий iOS также поддерживается на следующих 64-битных устройствах:
    - iPhone XS, XR, 11, SE 2020 (включая варианты Pro/Max)
    - iPad mini 5
    - iPad Air 3
    - См. вики-страницу [«A12/A13 Tethered»](https://github.com/qwvexm/iOKit-Legacy/wiki/A12-A13-Tethered)
- Восстановление до других неподписываемых версий без блобов поддерживается на следующих устройствах и в следующем диапазоне целевых версий:
    - iPhone 2G, 3G, 3GS, iPod touch 1, touch 2 — поддерживаются все версии
    - Информацию о поддержке джейлбрейка см. ниже
- [Непривязанное (untethered) восстановление iPod touch 3-го поколения и iPad 1 до iOS 6 (а для iPad 1 — также до iOS 7)](https://github.com/qwvexm/iOKit-Legacy/wiki/touch3-ios6)
- [Непривязанное (untethered) восстановление iPod touch 4-го поколения до iOS 7](https://github.com/qwvexm/iOKit-Legacy/wiki/touch4-ios7)
- Джейлбрейк 32-битных устройств и поддерживаемые версии:
    - iPhone 2G и touch 1 — с 3.1 по 3.1.3
    - iPhone 3G и touch 2 — с 3.1 по 4.2.1
    - iPhone 3GS — поддерживаются все релизные версии с 3.0 по 6.1.6
    - Остальные устройства — поддерживаются все релизные версии с 3.1.3 по 9.3.4
    - Подробнее — на вики-странице [«Jailbreaking»](https://github.com/qwvexm/iOKit-Legacy/wiki/Jailbreaking)

## Поддерживаемые ОС и дистрибутивы

#### Поддерживаемые архитектуры: x86_64, arm64

- **macOS** 10.11 и новее
    - Рекомендуется macOS 12.6 и новее
- [**Ubuntu**](https://ubuntu.com/) 22.04 и новее, а также дистрибутивы на базе Ubuntu, например [Linux Mint](https://www.linuxmint.com/)
- [**Fedora**](https://fedoraproject.org/) 36 и новее, [Atomic Desktop](https://fedoraproject.org/atomic-desktops/) (Silverblue, Kinoite, [Bazzite](https://bazzite.gg/) и т. д.) также поддерживаются
- [**Debian**](https://www.debian.org/) 12 Bookworm и новее, Sid, а также дистрибутивы на базе Debian
- [**Arch Linux**](https://www.archlinux.org/) и дистрибутивы на базе Arch, например [CachyOS](https://cachyos.org) и [SteamOS](https://store.steampowered.com/steamos/)
- Менее протестированные дистрибутивы: [**openSUSE Tumbleweed**](https://get.opensuse.org/tumbleweed/), [**Gentoo**](https://www.gentoo.org/), [**Void Linux**](https://voidlinux.org/)

## Используемые инструменты и прочее
- curl
- [bspatch](https://github.com/qwvexm/bsdiff)
- [powdersn0w_pub](https://github.com/dora2-iOS/powdersn0w_pub) — dora2ios; [форк qwvexm](https://github.com/qwvexm/powdersn0w_pub)
    - [Большинство используемых эксплойт-рамдисков взяты из репозитория kok3shidoll](https://github.com/kok3shidoll/untitled)
    - [Эксплойт-рамдиск для iPhone 5C 7.0.x — от m1zole](https://github.com/m1zole/untitled_pub)
    - [Остальные рамдиски для iPhone 5/5C — из репозитория iloader от Ralph0045](https://github.com/Ralph0045/iloader)
    - [Эксплойт-рамдиск для iPad 1 — от Ralph0045](https://github.com/Ralph0045/iBoot-5-Stuff)
    - [Следующие эксплойт-рамдиски — от Pingzi610](https://github.com/Pingzi610/iloader)
        - iPhone3,2 7.1.2
        - iPad mini 1 7.0.x и 7.1.x
        - iPad 2 7.0.x и 7.1.x
        - iPad 2 Rev A 7.0.x
        - iPad 3 7.1.x
        - iPad 4 7.0.x и 7.1.x
        - iPod touch 5 7.0.x
    - [Рамдиски 5.x для iPad 2 и iPhone 4S — от tuanemss](https://github.com/tuanemss/iBoot-Exploit-Stuff/releases/tag/5.1.1)
    - [Рамдиск DRA v6 для iPad 2 cellular — от tuanemss](https://github.com/tuanemss/De-Rebus-Antiquis-v666/tree/main/payloadGenerator/targets/iPad2%2C2/10B329)
- [De-Rebus-Antiquis-v6](https://github.com/synackuk/De-Rebus-Antiquis-v6) — [synackuk](https://github.com/synackuk) и [Pingzi610](https://github.com/Pingzi610/De-Rebus-Antiquis-v6)
- [ipwndfu](https://github.com/qwvexm/ipwndfu) — axi0mX; форк qwvexm
- [iPwnder32](https://github.com/dora2ios/iPwnder32) — dora2ios
- [ipwnder_lite](https://github.com/qwvexm/ipwnder_lite/tree/old) — dora2ios; форк qwvexm
- [iPwnder32](https://github.com/qwvexm/iPwnder32) libusb — dora2ios; форк qwvexm (используется только для AppleTV3,2)
- [gaster](https://github.com/qwvexm/gaster) — 0x7ff; форк qwvexm
- [primepwn](https://github.com/qwvexm/primepwn)
- [a6meowing](https://github.com/kok3shidoll/a6meowing) — dora/kok3shidoll; [форк qwvexm](https://github.com/qwvexm/a6meowing) с изменениями от [retr0id](https://github.com/DavidBuchanan314/a6meowing) для поддержки Linux
- [daibutsuCFW](https://github.com/qwvexm/daibutsuCFW) — dora2ios; форк qwvexm
- [libimobiledevice](https://github.com/qwvexm/libimobiledevice) — libimobiledevice
- [libirecovery](https://github.com/qwvexm/libirecovery) — libimobiledevice; форк qwvexm с изменениями от [testingthings](https://github.com/justtestingafewthings/libirecovery)
- [libideviceactivation](https://github.com/libimobiledevice/libideviceactivation) — libimobiledevice
- [ideviceinstaller](https://github.com/libimobiledevice/ideviceinstaller) — libimobiledevice
- [static-cross-openssh](https://codeberg.org/binary-manu/static-cross-openssh) — бинарные файлы scp и ssh (используются только на Linux)
- [Motrix](https://github.com/agalwood/Motrix) — бинарные файлы aria2c
- [Plumesign](https://github.com/claration/Impactor) — claration (используется для сайдлоадинга)
- [tsschecker](https://github.com/1Conan/tsschecker) — tihmstar; форк 1Conan (v413)
- [darkhttpd](https://github.com/qwvexm/darkhttpd)
- [x8A4](https://github.com/Cryptiiiic/x8A4) — Cryptiiiic (для получения Cryptex seed)
- [futurerestore](https://github.com/qwvexm/futurerestore) — форк qwvexm (несколько веток, на основе [futurerestore nightly](https://github.com/futurerestore/futurerestore/))
- [iBoot32Patcher](https://github.com/qwvexm/iBoot32Patcher/) — форк Merculous с исправлениями от Pingzi610
- [idevicerestore](https://github.com/qwvexm/idevicerestore) — libimobiledevice; форк qwvexm с изменениями от [testingthings](https://github.com/justtestingafewthings/idevicerestore)
- [kloader от Odysseus](https://www.youtube.com/watch?v=fh0tB6fp0Sc)
- [kloader от axi0mX](https://github.com/axi0mX/ios-kexec-utils/blob/master/kloader) (используется только на iOS 4/5)
- [kloader для iOS 5](https://www.pmbonneau.com/cydia/com.pmbonneau.kloader5_1.2_iphoneos-arm.deb) (используется только на A5X с iOS 5)
- [jq](https://github.com/jqlang/jq)
- [partialZipBrowser](https://github.com/tihmstar/partialZipBrowser)
- [zenity](https://github.com/GNOME/zenity); [сборка для macOS](https://github.com/ncruces/zenity)
- Патчи A7 для 10.3.3 от [MatthewPierson](https://github.com/MatthewPierson/iPhone-5s-OTA-Downgrade-Patches)
- [datautils0](https://github.com/comex/datautils0) — comex (используется для kernel diff на iPad 2 с 4.3.x)
- [sshpass](https://github.com/qwvexm/sshpass)
- Bootstrap tar от [SpiritNET](https://invoxiplaygames.uk/projects/spiritnet/)
- [Aquila](https://github.com/staturnzz/aquila)
- [aquila_cdma](https://github.com/tuanemss/aquila_cdma)
- [BSPQMIShim](https://github.com/tuanemss/BSPQMIShim)
- [EverPwnage](https://github.com/qwvexm/EverPwnage) (на основе [daibutsu](https://github.com/kok3shidoll/daibutsu) — dora/kok3shidoll, Clarity)
- [Pangu](https://www.theapplewiki.com/wiki/Pangu)
- [p0sixspwn](https://www.theapplewiki.com/wiki/p0sixspwn)
- [evasi0n7](https://www.theapplewiki.com/wiki/Evasi0n7)
- [evasi0n](https://www.theapplewiki.com/wiki/Evasi0n)
- [g1lbertJB](https://github.com/g1lbertJB/g1lbertJB)
- [UntetherHomeDepot](https://www.theapplewiki.com/wiki/UntetherHomeDepot)
- [greenpois0n](https://github.com/OpenJailbreak/greenpois0n/tree/0f1eac8e748abb200fc36969e616aaad009f7ebf)
- Некоторые патчи из [PwnageTool](https://www.theapplewiki.com/wiki/PwnageTool), [sn0wbreeze](https://www.theapplewiki.com/wiki/sn0wbreeze), [redsn0w](https://www.theapplewiki.com/wiki/redsn0w), xpwn
- Многие патчи для 3GS сделаны с помощью патчеров Merculous (включая [Bundle-Creation](https://github.com/Merculous/Bundle-Creation))
- Tar-архивы SSH-рамдисков из [SSH-Ramdisk-Maker-and-Loader](https://github.com/Ralph0045/SSH-Ramdisk-Maker-and-Loader) от Ralph0045 и [ssh-rd](https://github.com/msftguy/ssh-rd) от msftguy
- 64-битные SSH-рамдиски основаны на [SSHRD_Script](https://github.com/verygenericname/SSHRD_Script) от Nathan (iOS 12+) и на iram tar от exploit3dguy из [iarchive.app](https://web.archive.org/web/20240324134204/https://ios7.iarchive.app/downgrade/making-ramdisk.html) (iOS 8)
    - [img4lib](https://github.com/xerub/img4lib) — xerub
    - [img4tool](https://github.com/tihmstar/img4tool) — tihmstar
- Инструменты для дампа IPA — форки от rcky844
    - [ipainstaller](https://github.com/rcky844/ipainstaller)
    - [Clutch](https://github.com/rcky844/Clutch)
- Патчи для восстановления iPhone X:
    - Метод от Mineek и Nathan
    - [Патчер restored_external](https://gist.github.com/mineek/16c2607c928477dcd273e680e40a1c90) от Mineek для даунгрейдов iPhone X до 14.3–15.x
    - [KPlooshFinder](https://github.com/plooshi/KPlooshFinder/tree/amfi-only)
    - [kerneldiff](https://gist.github.com/qwvexm/8c719b613ca28d6883552437bdd500de)
- Неофициальные апгрейды iPad 1 и iPod touch 3:
    - [SundanceInH2A](https://github.com/NyanSatan/SundanceInH2A) — NyanSatan
    - [ipad-1-ios-7](https://github.com/amy-and-nicole/ipad-1-ios-7) — amy-and-nicole и pwnerblu, также использует наработки из SundanceInH2A
- Неофициальные апгрейды iPod touch 4: исправления — вклад [pwnerblu](https://github.com/pwnerblu) и [Peterdobby](https://github.com/Peterdobby/)
- [kurouta dori](https://sep.lol/legacy/index.html) (turdus merula A6(X)) — dora/kok3shidoll (используется для pwn A6X на Linux и для привязанных восстановлений iOS 10)
- [surrealra1n](https://github.com/pwnerblu/surrealra1n) — pwnerblu и участники проекта (поддержка привязанного даунгрейда A12–A13 и связанная функциональность во многом основаны на этом проекте)
- [libdmg-apfs](https://github.com/qwvexm/libdmg-apfs) — [NSSpiral](https://github.com/NSSpiral/libdmg-apfs) (форк qwvexm для исправлений и сборки)
- [Lynx32](https://github.com/tuanemss/Lynx32) (для дампа 32-битных блобов) — tuanemss
- [Melder](http://repo.k0.tel/depictions/com.koutsie.melder.html) — koutsie; устанавливается вместе с Cydia как альтернативный/заменяющий менеджер пакетов
- [blackb0x](https://github.com/NSSpiral/blackb0x) — NSSpiral

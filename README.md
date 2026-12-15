# cardloyal.github.io

Статическая страница для ссылок-приглашений CardLoyal.

- `https://cardloyal.github.io/` — визитка и ссылки на приложение.
- `https://cardloyal.github.io/import?d=…` — открывает карты, которыми поделились,
  в приложении через `cardloyal://import?d=…`. `d` — сжатый deflate JSON в
  base64url без `%`-кодировок. Старый `?json=<percent-encoded>` тоже
  поддерживается.
- `.well-known/assetlinks.json` — Digital Asset Links для Android App Links
  (`https://cardloyal.github.io` → `ru.kopchan.cardloyal`).

## Отпечатки подписи

В `assetlinks.json` два SHA-256:

- release-сертификат (APK из GitHub Releases);
- debug-сертификат (`~/.android/debug.keystore`) — для проверки на эмуляторе.

Если ключ подписи сменится, обновите `sha256_cert_fingerprints` и закоммитьте.
Проверить отпечаток релизного APK:

```bash
apksigner verify --print-certs CardLoyal-*-universal.apk
```

## Публикация

GitHub Pages: ветка `main`, корень репозитория. Jekyll отключён файлом
`.nojekyll`, чтобы отдавался `.well-known/assetlinks.json`.

После публикации проверка:

```bash
curl -i https://cardloyal.github.io/.well-known/assetlinks.json
```
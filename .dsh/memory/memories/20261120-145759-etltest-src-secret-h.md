---
id: 20261120-145759-etltest-src-secret-h
scope: project
path: 
saved_at: 2026-11-20T14:57:59.208Z
tags: secrets, etltest, build
---

# ETLTest: не перезаписывать src/secret.h

В ETLTest файл src/secret.h содержит реальные учётные данные MQTT: он в репозиторий не входит (git-ignored) и восстанавливается копированием из приватного репозитория ETLSecrets (локально — `..\ETLSecrets\secret.h` рядом с проектами). Никогда не копировать поверх него src/secret.h.example: это шаблон с заглушками. Если файл потерян, восстановить из ETLSecrets и сверить SHA256 с источником.

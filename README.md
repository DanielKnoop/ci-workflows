# Wiederverwendbare GitHub Actions

PlatformIO-Projekte können Firmware parallel bauen, native Tests ausführen
und den Quellcode mit Cppcheck prüfen. Die Jobs benötigen nur Lesezugriff
auf den Quellcode. Sie führen keinen Upload auf Geräte durch.

```yaml
name: CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  platformio:
    uses: DanielKnoop/ci-workflows/.github/workflows/platformio.yml@v1
    with:
      environments: '["esp32doit-devkit-v1", "nodemcuv2"]'
      native: native
      cppcheck: true
```

Nur `environments` ist erforderlich. Optional überschreibt `platformio`
die Core-Version. Mit `artifacts: true` wird pro Umgebung die Datei
`firmware.bin` unter einem eindeutigen Namen sieben Tage gespeichert.
Dafür ausschließlich Builds mit öffentlichen Beispielwerten verwenden.
Für reproduzierbare Builds den Workflow auf eine Commit-ID festlegen.

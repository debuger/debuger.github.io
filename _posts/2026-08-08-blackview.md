---
title: 'Удаление ненужных приложений в BlackView BV5300Pro'
categories:
    - 'blackview'
    - 'android'
sources:
    - 'https://4pda.to/forum/index.php?showtopic=1078216'
---
Все банально - удалил данные приложения - вроде все работает

```
adb shell pm uninstall -k --user 0 com.blackview.frozenapp
adb shell pm uninstall -k --user 0 com.blackview.ai.vidgen
adb shell pm uninstall -k --user 0 com.blackview.ai.soundle
adb shell pm uninstall -k --user 0 com.blackview.userfeedback
adb shell pm uninstall -k --user 0 com.blackview.app.cloudfolder
adb shell pm uninstall -k --user 0 com.blackview.health
adb shell pm uninstall -k --user 0 com.blackview.weather
adb shell pm uninstall -k --user 0 com.blackview.ai.doki
adb shell pm uninstall -k --user 0 com.blackview.helper
adb shell pm uninstall -k --user 0 com.blackview.ai.imagex
adb shell pm uninstall -k --user 0 com.blackview.childmode
adb shell pm uninstall -k --user 0 com.blackview.browser
adb shell pm uninstall -k --user 0 com.blackview.fungamecenter
adb shell pm uninstall -k --user 0 com.akxgames.akx.com
adb shell pm uninstall -k --user 0 com.google.android.apps.fitness
adb shell pm uninstall -k --user 0 com.blackview.wallpaperpicker
adb shell pm uninstall -k --user 0 com.blackview.wallpaperpicker.overlay
adb shell pm uninstall -k --user 0 com.blackview.wallpaper
adb shell pm uninstall -k --user 0 com.android.manual
adb shell pm uninstall -k --user 0 com.blackview.artorial.client
adb shell pm uninstall -k --user 0 com.sparktube
adb shell pm uninstall -k --user 0 com.google.android.apps.youtube.music
adb shell pm uninstall -k --user 0 com.blackview.notebook
adb shell pm uninstall -k --user 0 com.blackview.leftscreen
adb shell pm uninstall -k --user 0 com.blackview.filetrans
adb shell pm uninstall -k --user 0 com.blackview.focusmode
```

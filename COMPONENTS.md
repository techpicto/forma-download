# Компоненты Forma 1.1.0

Программа работает без сети. Все движки лежат рядом с ней в папке `engines` и запускаются отдельными процессами.

## Внешние движки (папка `engines`)

| Компонент | Версия | Зачем нужен | Источник | Контрольная сумма | Лицензия |
|---|---|---|---|---|---|
| FFmpeg, ffprobe | 9.1, full build shared (gyan.dev) | Видео и звук | https://github.com/GyanD/codexffmpeg/releases/tag/9.1 | SHA-256 архива `d010a19b78d5eae62dca8d4c7f195acd56dae8ed6fb85f72821edd9437da2898`, сверена с опубликованной | GPL v3, `engines/ffmpeg/LICENSE` |
| qpdf | 12.4.4 (msvc64) | Объединение, разделение, поворот и сжатие PDF | https://github.com/qpdf/qpdf/releases/tag/v12.4.4 | SHA-256 архива `1923ff288877af3ed67dcf3cfa2ef17eebb7e7b230f6775beeb2aa85dbd6cdad`, сверена с опубликованной | Apache 2.0, `licenses/qpdf-LICENSE.txt`, `licenses/qpdf-NOTICE.md` |
| Tesseract OCR | 5.4.0.20240606 (UB Mannheim) | Распознавание текста | https://github.com/UB-Mannheim/tesseract/wiki | Взят из копии, уже установленной на этом ПК. `tesseract.exe` подписан Universität Mannheim; срок сертификата истёк, поэтому Windows не считает подпись действующей. С опубликованной суммой установщика не сверялся | Apache 2.0, `engines/tesseract/doc/LICENSE` |
| Модели Tesseract | tessdata_fast: rus, eng, dan, osd | Языки распознавания | https://github.com/tesseract-ocr/tessdata_fast | Хеши файлов сверены с репозиторием | Apache 2.0, `engines/tesseract/tessdata/LICENSE` |
| LibreOffice | 26.2.7 | Документы, таблицы и презентации в PDF | https://download.documentfoundation.org/libreoffice/stable/26.2.7/win/x86_64/ | SHA-256 MSI `480fecf759fc6393bd614fbf43753eb95a8198fc1a065d41b727e3b664cd1e59`, сверена с опубликованной; подпись The Document Foundation действительна | MPL 2.0 и другие, `engines/libreoffice/LICENSE.html`, `license.txt`, `NOTICE` |

Из LibreOffice убраны части, которые не нужны для преобразования: галерея, шаблоны, мастера, лишние языки интерфейса и словари. Программные файлы не изменялись.

FFmpeg распространяется по GPL v3. Исходный код сборки: https://github.com/FFmpeg/FFmpeg/commit/74e4393595, сценарии и сведения о библиотеках: https://www.gyan.dev/ffmpeg/builds/ и `engines/ffmpeg/README.txt`.
Исходный код LibreOffice: https://download.documentfoundation.org/libreoffice/src/26.2.7/.

## Встроенные библиотеки

| Компонент | Версия | Зачем нужен | Источник | Лицензия |
|---|---|---|---|---|
| .NET и WPF | 10 LTS, входит в комплект | Среда выполнения и окно | https://dotnet.microsoft.com (SDK 10.0.405, SHA-512 сверена) | MIT, `licenses/dotnet-LICENSE.txt`, `licenses/dotnet-NOTICES.txt` |
| Magick.NET Q8 x64 (ImageMagick) | 15.1.2 | Фото: JPG, PNG, WebP, AVIF, HEIC, TIFF, BMP, GIF | https://github.com/dlemstra/Magick.NET | Apache 2.0, `licenses/magick.net-LICENSE.txt`, `licenses/magick.net-NOTICE.txt` |
| PDFium | 161.0.8218 | Страницы и текст PDF | https://github.com/bblanchon/pdfium-binaries | BSD-3 и Apache 2.0, `licenses/pdfium-LICENSE.txt`; сборка MIT, `licenses/pdfium-binaries-LICENSE.txt` |
| Open XML SDK | 3.5.1 | Запись DOCX | https://github.com/dotnet/Open-XML-SDK | MIT, `licenses/openxml-LICENSE.txt` |
| MVVM Toolkit | 8.4.2 | Связь окна и данных | https://github.com/CommunityToolkit/dotnet | MIT, `licenses/communitytoolkit.mvvm-LICENSE.txt` |

Пакеты получены с nuget.org; подлинность проверяет NuGet.

## Что нужно от системы

- Windows 11 или Windows 10 версии 2004 и новее, 64 бита.
- .NET, Office и видеокарта с отдельной памятью не нужны.
- Intel Quick Sync используется для ускорения видео, если он есть и исправен. Без него кодирует процессор.

# Changelog

## 2.1.0 — 2026-12-03

**[EN]**
- Thai and English language files for the plugin name and description (the plugin has no settings screen, so there is no language switch; the YOOtheme panel text follows YOOtheme's own translations).
- Fixed: installing on Joomla 6 failed with "Class Joomla\CMS\Filesystem\Folder not found". The installer now uses the Joomla framework filesystem classes and skips the YOOtheme cache folder when YOOtheme is not installed.

**[TH]**
- เพิ่มไฟล์ภาษาไทยและอังกฤษสำหรับชื่อและคำอธิบายปลั๊กอิน (ปลั๊กอินนี้ไม่มีหน้าตั้งค่า จึงไม่มีปุ่มสลับภาษา ส่วนข้อความในแผง YOOtheme ใช้คำแปลของ YOOtheme เอง)
- แก้: ติดตั้งบน Joomla 6 ไม่ได้ ขึ้น "Class Joomla\CMS\Filesystem\Folder not found" ตอนนี้ตัวติดตั้งใช้คลาส filesystem ของ Joomla framework และข้ามโฟลเดอร์แคชของ YOOtheme เมื่อยังไม่ได้ติดตั้ง YOOtheme

## 2.0.5 - 2026-05-03

- Fixed FLEXIContent field values that were selectable in YOOtheme but rendered empty.
- Added robust fallback output for complex FLEXIContent field types: image, file, mediafile, sharedmedia, weblink, relation and address.
- Fixed image URLs to use public FLEXIContent thumbnails instead of protected `original` files.
- Fixed file fields to use FLEXIContent download routes when uploads are protected by `.htaccess`.

## 2.0.4 - 2026-05-03

- Fixed FLEXIContent custom fields not appearing in YOOtheme Dynamic Content by loading published non-core FLEXIContent fields into the source schema.
- Added URL mappings for FLEXIContent `image`, `file`, `mediafile` and `sharedmedia` fields.
- Added direct FLEXIContent file resolution for uploaded images, files and media files so YOOtheme elements can receive usable URLs.

## 2.0.3 - 2026-05-03

- Fixed unresolved `${builder.*}` placeholders in cached element configs.
- Resolved imported YOOtheme builder config so elements can be added from the Customizer library without JavaScript errors.
- Fixed remaining `${url:*}` placeholders that could produce `icon.svg%7D` and `iconSmall.svg%7D` 404 requests.

## 2.0.2 - 2026-05-03

- Fixed broken YOOtheme element icons in the Customizer library by normalizing cached element icon paths to real site URLs.
- Kept the lightweight BuilderConfig memory patch compatible with cached element data.

## 2.0.1 - 2026-05-02

- Added FLEXIContent category template assignment for YOOtheme Pro 5.
- Added FLEXIContent category options for BuilderConfig.
- Fixed YOOtheme 5 circular `BuilderConfig` resolution by using static config listeners.
- Fixed Customizer memory exhaustion caused by recursive source/builder config loading.
- Added installer sync for YOOtheme package and builder element cache.
- Added user and developer documentation.

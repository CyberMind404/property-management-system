# تعليمات تحويل الشعار من SVG إلى PNG لاستخدامه في Windows
# يمكن استخدام أدوات مثل Inkscape أو ImageMagick للتحويل

# استخدام ImageMagick (إذا كان متوفراً):
# convert assets/images/app_logo.svg -resize 256x256 assets/images/app_logo.png

# استخدام Inkscape (إذا كان متوفراً):
# inkscape -w 256 -h 256 assets/images/app_logo.svg -o assets/images/app_logo.png

# الشعار يجب أن يكون بحجم 256x256 بكسل للحصول على أفضل جودة في Windows
# يمكنك أيضاً إنشاء أحجام مختلفة:
# 16x16, 32x32, 48x48, 64x64, 128x128, 256x256 للاستخدام في ملفات .ico

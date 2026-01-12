# أنشئ ملف README.md أولاً
echo "# نظام تقارير تذاكر يمنية ✈️" >> README.md
echo "" >> README.md
echo "## وصف المشروع" >> README.md
echo "نظام متكامل لإدارة ومعالجة تقارير تذاكر الطيران لشركة الخطوط الجوية اليمنية" >> README.md

# أنشئ ملف .gitignore
echo "node_modules/" >> .gitignore
echo "dist/" >> .gitignore
echo ".env" >> .gitignore
echo "uploads/" >> .gitignore
echo "logs/" >> .gitignore
echo "*.log" >> .gitignore
echo ".DS_Store" >> .gitignore

# تأكد من أن الملفات قد أنشئت
ls -la

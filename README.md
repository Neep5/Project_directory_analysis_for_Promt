cat << 'EOF' > analyze.sh
#!/bin/bash

# Файл на выходе
OUTPUT="PROMPT.txt"
> "$OUTPUT"

# Список исключаемых папок и файлов
EXCLUDE="-not -path '*/.*' -not -path '*node_modules*' -not -path '*venv*' -not -path '*__pycache__*' -not -path '*dist*' -not -path '*build*' -not -path '*target*'"

echo "--- PROJECT STRUCTURE ---" >> "$OUTPUT"
# Формируем дерево (если установлен tree) или список файлов
if command -v tree >/dev/null 2>&1; then
    tree -I ".git|node_modules|venv|__pycache__|dist|build" >> "$OUTPUT"
else
    find . -maxdepth 3 $EXCLUDE >> "$OUTPUT"
fi

echo -e "\n--- FILE CONTENTS ---" >> "$OUTPUT"

# Перебор файлов и запись их содержимого
# Ограничение по типам файлов для экономии места (можно дополнить)
find . -type f \( -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.tsx" -o -name "*.go" -o -name "*.rs" -o -name "*.java" -o -name "*.c" -o -name "*.cpp" -o -name "*.h" -o -name "*.html" -o -name "*.css" -o -name "*.json" -o -name "*.md" -o -name "*.sh" -o -name "Dockerfile" -o -name "yaml" -o -name "yml" \) $EXCLUDE | while read -r file; do
    echo -e "\nFILE: $file" >> "$OUTPUT"
    echo "---" >> "$OUTPUT"
    # Удаляем лишние пустые строки для оптимизации объема
    sed '/^$/d' "$file" >> "$OUTPUT"
    echo "---" >> "$OUTPUT"
done

echo "Анализ завершен. Результат в файле $OUTPUT"
EOF
chmod +x analyze.sh && ./analyze.sh && rm analyze.sh





#!/bin/bash
# verify_installation.sh

echo "=== ПРОВЕРКА УСТАНОВКИ ==="

echo "1. CUDA:"
nvcc --version
echo ""

echo "2. NVIDIA Driver:"
nvidia-smi | grep "Driver Version"
echo ""

echo "3. TensorRT:"
trtexec --version | head -2
echo ""

echo "4. OpenCV Python:"
python3 -c "
import cv2
print(f'OpenCV version: {cv2.__version__}')
print(f'CUDA devices: {cv2.cuda.getCudaEnabledDeviceCount()}')
if cv2.cuda.getCudaEnabledDeviceCount() > 0:
    print('CUDA в OpenCV работает!')
    print(f'Build info: {cv2.getBuildInformation()}')
"

echo "5. OpenCV C++ (pkg-config):"
pkg-config --modversion opencv4
pkg-config --cflags opencv4
echo ""

echo "6. Проверка библиотек:"
ldconfig -p | grep -E "(cudnn|nvinfer|opencv)" | head -20

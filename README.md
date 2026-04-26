## Лабораторная работа 4
В данной лаборатоной работе нам предстояло настроить систему непрерывной интеграции для библиотек и приложений, с которыми мы работали в лабораторной работе 3. 
Нужно было настроить сборочные процедуры на различных операционных системах: на `Linux` и на `Windows`. 

Содержимое файла CI.yml

```sh
name: CI  # Название рабочего процесса, отображается в интерфейсе GitHub

# Триггеры запуска workflow
on:
  push:
    branches: [ main, master ]  # Запуск при пуше в ветки main или master
  pull_request:
    branches: [ main, master ]  # Запуск при создании Pull Request в main или master

# Задачи (jobs) — выполняются параллельно
jobs:
  build:
    # Стратегия матрицы: создает несколько параллельных запусков
    strategy:
      matrix:
        # Операционные системы для тестирования
        os: [ ubuntu-latest, windows-latest ]
        # Компиляторы для тестирования
        compiler:
          - cxx: g++       # Компилятор C++
            cc: gcc        # Компилятор C (добавлен для полноты, хотя в проекте нет .c файлов)
          - cxx: clang++
            cc: clang
        # Исключение ненужных комбинаций из матрицы
        exclude:
          - os: windows-latest      # На Windows не будем тестировать g++/gcc
            compiler:
              cxx: g++
              cc: gcc

    # Запуск на каждой ОС из матрицы
    runs-on: ${{ matrix.os }}

    # Шаги, выполняемые последовательно в каждом задании
    steps:
      # Шаг 1: Клонирование репозитория
      - uses: actions/checkout@v4

      # Шаг 2: Установка CMake на Linux
      - name: CMake for Linux
        if: runner.os == 'Linux'  # Запускать только на Linux (==, а не =!)
        run: |
          sudo apt-get update              # Обновление списка пакетов
          sudo apt-get install -y cmake   # Установка CMake (-y автоматически подтверждает)
          
      # Шаг 3: Установка Clang на Windows
      - name: Clang for Windows
        if: runner.os == 'Windows'        # Запускать только на Windows
        shell: pwsh                       # Использование PowerShell (важно для Windows)
        run: |
          # Chocolatey — менеджер пакетов для Windows (аналог apt)
          choco install llvm -y           # Установка LLVM (включает clang, lld, lldb)
          # Добавление пути к компилятору в GITHUB_PATH для доступа в следующих шагах
          echo "C:\Program Files\LLVM\bin" | Out-File -FilePath $env:GITHUB_PATH -Encoding utf8 -Append
          # | Out-File                    2. Передает строку в команду записи в файл
          #   -FilePath $env:GITHUB_PATH  3. Указывает файл: переменная окружения GITHUB_PATH
          #   -Encoding utf8              4. Кодировка UTF-8 (для поддержки русских символов)
          #   -Append                     5. Добавляет в конец файла (не перезаписывает)
          
      # Шаг 4: Конфигурация CMake
      - name: CMake
        shell: bash                       # Использование Bash для кроссплатформенности
        run: |
          # Генерация файлов сборки в папке build
          cmake -B build \                # -B build: директория для сборки
            -G "Unix Makefiles" \         # Генератор: создает Makefile (работает и на Windows через Git Bash)
            -DCMAKE_CXX_COMPILER=${{ matrix.compiler.cxx }} \  # Явное указание компилятора C++
            -DCMAKE_C_COMPILER=${{ matrix.compiler.cc }}       # Явное указание компилятора C
            
      # Шаг 5: Сборка проекта
      - name: Build
        run: cmake --build build          # Запуск сборки в папке build

      # Шаг 6: Запуск приложения hello_world
      - name: Hello_world
        shell: bash
        run: |
          # Проверка ОС: на Windows файл имеет расширение .exe, на Linux — нет
          if [ "${{ matrix.os }}" = "windows-latest" ]; then
            ./build/hello_world/hello_world.exe
          else
            ./build/hello_world/hello_world
          fi
          
      # Шаг 7: Запуск приложения solver
      - name: Solver
        shell: bash
        run: |
          # Проверка ОС: на Windows файл имеет расширение .exe, на Linux — нет
          if [ "${{ matrix.os }}" = "windows-latest" ]; then
            # Передаем коэффициенты уравнения (3, 10, 3) -> 3x^2 + 10x + 3 = 0
            echo "3 10 3" | ./build/solver/solver_app.exe
          else
            echo "3 10 3" | ./build/solver/solver_app
          fi
```

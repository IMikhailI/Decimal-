# Decimal on C

<p align="center">
  Учебная реализация десятичного типа и операций над ним на C.
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-00599C?logo=c&logoColor=white">
  <img alt="Build" src="https://img.shields.io/badge/Build-Make-427819?logo=gnu&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-Unit%20tests-2E8B57">
</p>

Код разделён на арифметику, сравнения, преобразования и вспомогательные функции. Публичные типы и объявления собраны в **s21_decimal.h**.

## Сборка и тесты

~~~bash
make
make test
~~~

Проектные цели включают сборку библиотеки, тесты, покрытие и очистку. Для их параметров и зависимостей смотрите корневой **Makefile**.

## Структура

- **arifmetic/** — арифметические операции.
- **compare/** — сравнения значений.
- **convert/** — преобразования типов.
- **other_functions/** — дополнительные операции.
- **tests/** — модульные тесты.
- **helpers.c** — вспомогательные функции.
# Правила составления r скриптов.

Скрипт должен начинаться со следующих строк
Получения списка аргументов,

`args <- commandArgs(trailingOnly = TRUE)`

где список аргументов:
1. путь к файлу со скриптом `args[0]`
2. список станций (id) `args[1]`
3. путь к рабочей папке `args[2]`

Указание папки для установки R пакетов (дефолтный путь и путь к рабочей папке)

`.libPaths( c( .libPaths(), args[2]) )`

Указание рабочей среды

`setwd(args[2])`

Установка необходимых пакетов

`install.packages("frbs", lib = args[2], repos = "http://cran.rstudio.com/",quiet = T)`

Получение входящих данных для анализа (in.csv генерируется автоматически программой)

`input_data <- read.table("in.csv", header=TRUE, sep=",")`

[Пример правильно построенного скрипта](https://github.com/Denilisium/uzd/blob/master/r-scripts/frbs.R)



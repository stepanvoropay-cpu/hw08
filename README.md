## Задание 1

Узнаём наш ip на Kali Linux командой: "ip a" (10.0.2.5). Открываем порт 4444 командой: "sudo nc -lvnp 4444".

На машине Windows отключаем антивирус:

![Antivirus Off](./image/image1.jpg)

Добавим правило для брфндмауэра, чтоб он не блокировал подключения по 4444 порту:

![Firewall Rule](./image/image2.jpg)

Прописываем команду в PowerShell для подключения к Kali Linux:

![Revers Shell Command](./image/image3.jpg)

Ловим соединение на Kali Linux и проверяем "кто мы?":

![Reverse Shell](./image/image4.jpg)

Удаляем событие подключения в журнале Windows (Applications and Services Logs > Microsoft > Windows > NetworkProfile > Operational):

![Event Viewer](./image/image5.jpg)

## Задание 2

Создаём скрипт для сохранения логов в файл в течении 5 минут и устанавливаем ему тип для всех файлов:

![Script File](./image/image6.jpg)

Скачиваем службу "nssm" с официального сайта распаковаваем zip файл и создаём службу через powershell:

```
\nssm.exe install ProcessMonitorService
```

В GUI устанавливаем следующие параметры:

```
Path: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Startup directory: C:\Windows\System32\WindowsPowerShell\v1.0
Arguments: -ExecutionPolicy Bypass -File "C:\ProcessMonitor.ps1"
```

Запускаем службу и проверяем её статус (должно показать: Running):

```
\nssm.exe start ProcessMonitorService
\nssm.exe status ProcessMonitorService
```

Запускаем для проверки несколько программ (calc, notepad) и выводим содержимое лог файла в терминал (type C:\Users\user\ProcessLog.txt):

![Script File](./image/image7.jpg)

Останавливаем и удаляем службу следующими командами:

```
\nssm.exe stop ProcessMonitorService
\nssm.exe remove ProcessMonitorService
```

Находим события создания и удаления в журнале (eventvwr.msc), номер событий 7045, и удаляем их:

![Script File](./image/image8.jpg)

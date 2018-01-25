Welcome to the Psychson wiki!
Информация на русском языке
http://dmyt.ru/forum/viewtopic.php?t=383

Флэш-накопители в которых установлен поддерживаемый контроллер. Но учтите что иногда в одну и ту же модель производитель может установить разные контроллеры:

    Список основан на откликах пользователей, которые обнаружили в приведенных ниже моделях флэш-накопителей поддерживаемый контроллер (PS2251-03 (2303)):
    Patriot 8GB Supersonic Xpress*
    Kingston DataTraveler 3.0 T111 8GB
    Silicon power marvel M60 64GB
    Patriot Stellar 64 Gb Phison
    Toshiba TransMemory-MX USB 3.0 16GB
    Toshiba TransMemory-MX USB 3.0 8GB
    Kingston DataTraveler G4 64 GB
    Patriot PSF16GXPUSB Supersonic Xpress 16GB
    Silicon Power 32GB Blaze B30 (SP032GBUF3B30V1K)**
    Kingston Digital 8GB USB 3.0 DataTraveler (DT100G3/8GB)* - Using PS2251-03 (Программа DriveCom.exe не работает для этой флэшки, вам понадобится Phison MPALL Tools для прошивки.)

* Иногда в этой модели может стоять чип PS2251-07
**Пользователь Banderas91 сообщил что во флешке Silicon Power 32GB Blaze B30 иногда устанавливают чип Phison PS2306 который не поддерживается на данный момент

    Пользователи сообщили что на приведенных ниже флэш-накопителях с контроллером PS2251-03 (2303) не получилось загрузиться с прошивкой 1.03.53:
    SanDisk Ultra 16Gb USB 3.0 SDCZ48-016G

    Не поддерживаемые устройства:
    Все устройства на контроллерах Phison использующие USB 2.0
    Kingston Digital 8GB USB 3.0 DataTraveler (DT100G3/8GB) - PS2251-07

Необходимое ПО:

    Visual Studio 2012 Express (для компиляции инструментов. Не обязательно) - http://www.microsoft.com/en-us/download ... x?id=34673
    SDCC (Small Device C Compiler) (для создания прошивок и патчей. Обязательно)* - http://sourceforge.net/projects/sdcc/files/
    Java Runtime Environment 7 (для запуска Duckencoder.jar) - http://www.oracle.com/technetwork/java/ ... 32155.html
    Duckencoder.jar (для компиляции скриптов Rubberry Ducky) - https://github.com/hak5darren/USB-Rubbe ... /Downloads

*SDCC обязательно ставить в папку "C:\Program Files\SDCC" !!!

    Кастомные прошивки и программы прошивальщики - https://github.com/adamcaudill/Psychson
    Оригинальные утилиты (вроде MPALL) а также образы и прошивки - http://www.usbdev.ru/files/phison/
    Образы и прошивки для PS2251-03 (прямая ссылка) - http://www.usbdev.ru/?wpfb_dl=777
    Утилита для извлечения информации о флэшке (Flash Drive Information Extractor) - http://www.antspec.com/usbflashinfo/
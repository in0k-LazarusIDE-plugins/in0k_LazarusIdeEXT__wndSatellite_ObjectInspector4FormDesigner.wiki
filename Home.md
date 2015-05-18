### Описание

Эксперт (*[Experts]*) для среды разработки *[Lazarus IDE]*.

###### Добавляемые функции IDE
При получении фокуса окном *"[Form Editor]"* *поднимает* окно 
*"[Object Inspector]"* на второй план (перемещает окно "*Object Inspector*" по
последовательности Z-Order непосредственно под активное окно "*Form Editor*").

### Пример применения
Допустим, работая в редакторе исходного кода *"[Source Editor]"* и имея расположение окон *(a)*, нажав клавишу **F12**, для перехода в режим редактирования формы, получим следующую картинку *(с)*

| *(a)* | *(b)* | *(с)* |
|---|---|---|
|[[IDE_img_A.png]]| **F12** |[[IDE_img_C.png]]|

где:
  
1. окно *"[Form Editor]"* получившее фокус
2. окно *"[Object Inspector]"* автоматически перемещенное (поднятое) на "второй" план.

### Настройка и установка

1. Скопировать исходники в любую удобную директорию `<$someDir>`.
2. Открыть файл `<$someDir>/in0k_lazExt_aBTF_ObjectInspector.lpk` в **Lazarus IDE**.
3. Настроить редактируя файл `<$someDir>/in0k_lazExt_aBTF_ObjectInspector_INI.inc`.
4. Скомпилировать и установить пакет.

[Lazarus IDE]: http://www.lazarus-ide.org/
[Experts]: http://wiki.lazarus.freepascal.org/Extending_the_IDE#Overview
[Form Editor]: http://wiki.freepascal.org/IDE_Window:_Form_Editor
[Object Inspector]: http://wiki.freepascal.org/IDE_Window:_Object_Inspector
[Source Editor]: http://wiki.freepascal.org/IDE_Window:_Source_Editor

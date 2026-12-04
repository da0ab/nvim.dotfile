# nvim.dotfile
my nvim

```
             ▄▄▄▄ 
            ▀▄██▄▀      ▄ 
     █       ▄██▄       ▀   ▄   
 ▄▀▀██ ▄▄▄█▄ █▄▄█ █▄▄▄█ █▀█▀▄   
 ▀██▀█ ▄█▄██ ▄██▄ █▄█▄█ █████   
  ▄▄█▀ █▀▀ █ █▀▀█ █ ▀ █ ▀▄▄▄▀   

```

##  Базовые клавиши

```
<Space>a    — выделить все и скопировать сразум
<Space>s    — сохранить
<Space>sv   — вертикальный сплит
<Space>sh   — горизонтальный сплит
<Space>st   — терминал в сплите
<Space>n    — nnn   
<Space>n    — nnn   
<Space>z    — замена в файлек
rSpace>ff   — поиск замена  
<Space>m    — оборачивание тегами 
<Space>cl   - html клинер
<Space>j    — PageDown
<Space>k    — PageUp
<Space>2    — выделить строку без пробелов
<Space>3    — выделить внутри тега
<Space>4    — выделить тег полностью
<Space>5    — удалить пустые строки
<Space>6    — схлопнуть пустые строки
<Space>0    — вставка из словаря сниппетов 
<Space>a    — выделить всё
<C-a>       — выделить всё
<C-d>       — дублировать строку/выделение
<S-h>/<S-l> — вкладки
<C-h/j/k/l> — сплиты
<F1>        — сохранить (из любого режима)
```

## HTML 


── VISUAL (обернуть выделение) ──────────────────

```
bb    — <strong>
bbb   — <b>
ii    — <em>
iii   — <i>
pp    — <p>

s1    — <h1>
s2    — <h2>
s3    — <h3>
s4    — <h4>
s5    — <h5>
s6    — <h6>
s2t   — <h2 class="title">

sd    — <div>
sdd   — <div class="">
se    — <section>
sec   — <section class="main">
sp    — <span>
spc   — <span class="">
su    — <ul>
sl    — <li>

si    — <img src="images/...">
sil   — <img class="iPop-img">
siv   — <img class="iPop-video">

sa    — <a href=""> (курсор в href)
saa   — <a href="URL">URL</a>
sat   — <a target="_blank" rel="nofollow">
saat  — <a href="https://..." target="_blank">
s@    — mailto:
st    — tel:

ss    — <!-- -->
sc    — /* */
sx    — /* ---- ---- */

sq    — «»
det   — <details><summary>Вокруг текста без заголовка
sum   — <details><summary>Вокруг заголовка

```

── INSERT (HTML) ────────────────────────────────

```
<C-Enter>  — <br>
<C-CR>     — <br>
\a         — <a id="" class="anchor"></a>
\<Space>   — &nbsp;
\i         — id=""
\c         — class=""
\l         — <hr>
\s         — <style type="text/css"> </style>
\j         — <script type="text/javascript" src="js"> </script>
\css       — <link rel="stylesheet" href="css/ProTo.min.css?v=0.0.1">
\sh        — #!/bin/bash
\py        — #!/usr/bin/env python3 + coding

```

── INSERT (CSS) ─────────────────────────────────

```
\w    — width:;
\h    — height:;
\v    — var(--);
\ff   — color: #fff;
\b    — border: 1px solid #ddd;
\1    — !important
\fw   — font-weight: bold;
\bg   — background: transparent url(../images/) no-repeat center;

```

── INSERT (прочее) ──────────────────────────────

```
\-    –
\ve   — ?v=0.0.1
```


## Скрипт  установки 

```
chmod +x nvim-restore.sh

./nvim-restore.sh
```
## Или в ручную

```
git clone https://github.com/neovim/neovim.git
cd neovim
make -j$(nproc) CMAKE_BUILD_TYPE=Release
sudo make install
```
## Доп софт

```
sudo apt update 
&& sudo apt install 
ninja-build gettext cmake unzip curl build-essential git fzf ripgrep fd-find nnn xclip

cargo install stylua
```


## Плагины

###  Интерфейс и внешний вид

  - **alpha-nvim** настраиваемый стартовый экран (greeter screen)
  - **nord.nvim** цветовая схема на основе палитры Nord, написанная на Lua, с поддержкой Treesitter
  - **indent-blankline.nvim** отображает вертикальные направляющие для уровней отступов, помогая различать вложенность кода
  - **nvim-web-devicons** предоставляет иконки Nerd Font для файлов (например, значки для .lua, .js), которые используют lualine, telescope и другие плагины
  -  **lualine.nvim** быстрая и настраиваемая строка состояния, отображающая режим, информацию о файле, статус Git и т.д.


### Поиск и навигация
  - **fzf-lua** высокопроизводительный инструмент нечёткого поиска 
     ``<leader>ff Найти файлы по имени``
     ``<leader>fg Поиск по тексту в  файлах``
     ``<leader>fb  Открытые буферы``

  - **harpoon** «закладки» для файлов. Позволяет отметить несколько ключевых файлов в проекте и быстро переключаться между ними (например, между контроллером, сервисом и тестом)
      ``<leader>b показать список``
      ``<leader>B добавить файл в список``


  - **nnn.vim** интеграция файлового менеджера nnn 
      ``<leader>n``


### Ядро и зависимости

  - **lazy.nvi** современный менеджер плагинов, отвечающий за установку, обновление, отложенную загрузку и управление всеми плагинами 

  - **penary.nvim** библиотека функций Lua, предоставляющая утилиты для асинхронности, работы с путями, тестирования и т.д., от которой зависят многие плагины (например, telescope, harpoon)


### Редактирование и разработка

 - **match.nvim** плагин для поиска/замены  
    ``<leader>z``  

 - **conform.nvim** форматирование кода с поддержкой различных форматтеров (например, stylua, prettier)

Эта страница описывает ручную установку Trilium на ваш сервер.

## Требования

Trilium это [node.js](http://nodejs.org/) приложение. Поддерживаемая (протестированная) версия node.js - самая последняя 10.X.X (обратите внимание, что node.js 10 старше 10.5.0 содержит ошибки и не работает).

Вы можете проверить версию своего node js с помощью этой команды (необходимо установить node.js):
~~~~
node --version
~~~~

Если в вашем дистрибутиве Linux есть только устаревшая версия node.js, вы можете взглянуть на [[installation instructions|https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions]] на сайте node.js который охватывает самые популярные дистрибутивы.

### зависимости

Существуют некоторые зависимости, необходимые в основном для поддержки изображений. Вы можете увидеть команду для Debian и его производных (например, Ubuntu) ниже:

~~~~
sudo apt install libpng16-16 libpng-dev pkg-config autoconf libtool build-essential nasm libx11-dev libxkbfile-dev
~~~~

## Установка 

### Загрузка
Вы можете скачать исходный код zip/tar с [[latest release|https://github.com/zadam/trilium/releases/latest]] или клонировать репозиторий git из стабильной ветки командой ```git clone -b stable https://github.com/zadam/trilium.git```

## Установка
~~~
cd trilium

# загружает все node зависимости
npm install
~~~~

## Запуск

~~~~
cd trilium

# используя nohup чтобы убедиться, что Trilium продолжает работать после выхода пользователя из системы
nohup node src/www &
~~~~

Application by default starts up on port 8080, so you can open your browser and navigate to http://localhost:8080 to access Trilium (replace "localhost" with your hostname).

## TLS

Don't forget to [[configure TLS|TLS configuration]], which is required for secure usage!
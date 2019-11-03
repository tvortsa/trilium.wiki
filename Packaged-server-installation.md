Это по сути Trilium sources + node modules + node.js runtime packaged в одном 7z файле.

## Шаги

* ssh на ваш сервер
* используйте `wget` (или `curl` или что угодно) чтобы скачать скачать последние [
trilium-linux-x64-server-[VERSION].7z](https://github.com/zadam/trilium/releases/latest) (notice -server suffix) на ваш сервере
* распаковать архив, например с помощью `p7zip -d trilium-linux-x64-server-[VERSION].7z`
* `cd trilium-linux-x64-server`
* `./trilium.sh`
* Вы можете открыть браузер и открыть http://[your-server-hostname]:8080 и вы должны увидеть Trilium initialization page

Проблема с вышеуказанными шагами заключается в том, что после закрытия SSH соединения, процесс trilium прекращается.
Чтобы избежать этого, убей его (с `CTRL-C`) и запусти снова вот так: `nohup ./trilium &`

## Общие проблемы

### устаревший glibc

```
Error: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by /var/www/virtual/.../node_modules/@mlink/scrypt/build/Release/scrypt.node)
    at Object.Module._extensions..node (module.js:681:18)
    at Module.load (module.js:565:32)
    at tryModuleLoad (module.js:505:12)
```

If you get an error like this, you need to either upgrade your glibc (typically by upgrading to up to date distribution version) or use some other [[server installation]] method.

## TLS

Не забудь [[configure TLS|TLS configuration]], что требуется для безопасного использования!

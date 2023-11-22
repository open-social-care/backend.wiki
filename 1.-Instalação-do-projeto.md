## Executando o projeto em ambiente de desenvolvimento

1. Clone o projeto:

     `$ git clone https://github.com/open-social-care/backend.git`

2. No terminal acesse a pasta do projeto e rode o comando:

     `./vendor/bin/sail up`

## Observações:

* Utilize o comando a seguir para parar o ambiente docker sail: `./vendor/bin/sail stop`.
* Recomendado a utilização de um alias `sail` no shell para facilitar o comando `./vendor/bin/sail`, para isso [configure conforme documentação](https://laravel.com/docs/10.x/sail#configuring-a-shell-alias).
* Para esse projeto é utilizado o laravel sail, logo ao rodar os comandos `php artisan ...` é necessário usar `sail artisan ...`
* Se ao rodar o comando `./vendor/bin/sail up` e tiver o erro **_sh: vendor/bin/sail: No such file or directory_** tente rodar o seguinte comando no terminal:
 
    `docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v $(pwd):/var/www/html \
        -w /var/www/html \
        laravelsail/php81-composer:latest \
       composer install --ignore-platform-reqs
   `



Usaremos o padrão de MVC neste projeto.

## VIEW

* Pastas : public - pasta raiz da view, tudo referente a view ficará dentro desta pasta
** public/assets - pasta onde estará nossas pasta de scripts, scss e fontes, e os scripts principais com o scss principal.
** public/assets/scripts - pasta onde terá os scripts de cada pagina
** public/assets/scss - pasta onde terá nossos arquivos sass
** public/assets/fonts - pasta com as fontes do projeto

## CONTROLLER
Nosso controller funcionará apenas para entregar informação para nossa view, funcionará mais como uma api.

* Pasta : app/Http/Controllers
* Nome: Criar sempre com o padrão de "ObjetoController".
* Comentarios : Sempre usar padrão de comentario nos métodos com @author, @description, @params, @return.
* Padrão : PSR-4
* Comando para criação de model : php artisan:make controller NomeController.

## MODEL
Nosso model será onde lidaremos com o banco, será necessário apenas quando o laravel não nos entregar o que precisamos

* Pastas : app - Sim os models ficam na pasta app do laravel por padrão
* Nome : Usar como padrão apenas o nome do objeto "Objeto".
* Padrões os mesmos do Controller.
* Comando para criação de model : php artisan:make model Objeto (Não precisará desse comando se o model for criado junto com a migration).

## HELPERS
Os helpers funcionaram para nos ajudar com funções específicas, como um upload de imagem em ajax, funções de validações padrões e etc.

* Pastas : app/Helpers
* Nome : Usar como padrão "nomeFeatureHelper"
* Comentarios : Sempre usar padrão de comentario nos métodos com @author, @description, @params, @return.
* Padrão : PSR-4

## ROTAS
As rotas serão utilizadas apenas para nos entregar dados, então usaremos o padrão de "/data/caminho" para quanto for request, as da view serão tratadas pelo vueJs.

* Pastas : routes e routes/Objeto
* Padrões : criaremos uma pasta dentro de rotas para um objeto nosso, para deixar mais organizado, e iremos chamar dentro do arquivo web.php dentro da pasta routes.
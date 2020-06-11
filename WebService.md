## Requisição Simples

Utiliza requisições GET e POST.

```
http://www.example.com/api-path?method=login&email=name@mail.com&senha=123
```

* `api-path` O caminho da API definido no manifest.
* `method=login` Será o método executado na classe da API.
* O restante dos dados serão passados para a API no primeiro parâmetro do método chamado.

Mapa da classe no manifest:
```json
{
  "map": {
    "api-path": {
      "class": "APIs\\API"
    }
}
```

```php
<?php
namespace APIs;

use Blazar\Component\WebService\WebService;

class API extends WebService {

    public function login($request_data) {
        return (isset($request_data['email']) && isset($request_data['senha']));
    }

}
```

## Requisição para múltiplas APIs

Utiliza requisições GET e POST.

```
http://www.example.com/api-path?multi_request=true&params={"0-l0k1fn":{"name":"value","method":"api1/search"},"0-l0k11n":{"name":"joao","method":"api2/update_name"}}
```

* `api-path` O caminho da API definido no manifest.
* `multi_request=true` Informa que é uma requisição para várias APIs.
* `params` Os dados das APIs. O resultado de cada API será retornado com a mesma chave usada no seu parâmetro.


Para o multirequest funcionar, é necessária uma classe para controlar as outras APIs:

```json
{
  "map": {
    "api-path": {
      "class": "Blazar\\Component\\WebService\\WebService",
      "controller": true,
      "sub": {
        "api1": {
          "class": "APIs\\API1"
        },
        "api2": {
          "class": "APIs\\API2"
        }
      }
    }
}
```

### Requisição no padrão RESTful

A classe dessa API deve possuir um método para cada requisição.\
Quando uma requisição for recebida, o método com nome equivalente(em minúsculo) na classe será executado.  

```json
{
  "map": {
    "restful": {
      "class": "APIs\\RESTful",
      "restful": true
    }
}
```

```php
<?php
namespace APIs;

use Blazar\Component\WebService\WebService;

class RESTful extends WebService {

    public function put() {
        return 1+1;
    }

    public function get() {
        return 1+2;
    }

}
```


O "manifest.json" é arquivo responsável pela configuração e comportamento do sistema.

## Configs
Configuração para o comportamento do framework.

* force_https -> _boolean_ - Se true, acessa apenas via https
* force_www -> _int_ - -1 -> sem www, 0 -> com ou sem e 1 apenas com www)
* max_img_width -> _int_ - Limite maximo da largara das imagens enviadas
* max_img_height -> _int_ - Limite maximo da altura das imagens enviadas
* max_upload_filesize -> _string_(10MB) - Limite maximo de tamanho de arquivos enviados
* logs_online -> _boolean_ - Se o servidor deve gerar o arquivo logs.txt no servidor
* cors -> _array|string_ - Libera cross origin para um dominio ou para uma lista(Ex: "http://192.168.1.100" ou \["http://192.168.1.100", "http://localhost"])
* console_url -> string - A url para onde os logs serão enviados(Padrão é http:localhost:4000)

Acessivel no php via "Manifest::getConfig(\[Indice])".
  
## data
Informações para a Aplicação.\
Qualquer dado pode ser adicionado para ser usado na aplicação.

Apenas "name" e "version" são obrigatorios.

**Exemplo:**\
```
"data": {
  "name": "Projeto",
  "version": "1.0.0",
  "email_contato": "email@email.com" 
},
```

Acessivel no php via "Manifest::getData(\[Indice])".

## dbs
Configurações de bancos de dados do sistema

```
...
"dbs": {
  (nome do banco): {
    "drive": "mysql",
    "host": "",
    "user": "",
    "pass": "",
    "db": ""
  },
  (nome do banco): {
    "drive": "mysql",
    "host": "",
    "user": "",
    "pass": "",
    "db": ""
  },
  ...
}
...
```

Acessivel no php via "Manifest::getDB(\[Indice])".

## map
Mapa de acesso via URL

Informa qual classe será chamada dependendo do parametro que foi informado.

* O indice representa o nome do parametro passado pela URL e o "class" guarda o nome e o namespace da classe que será chamada.
* O indice "main" é obrigatorio, mas deve existir em apenas um parametro em cada nivel. O indice com "main" true será chamado caso
não encontre nenhum indice com parametro informado na URL, esse ciclo irá se repetir ate não existir mais um indice "sub".
* Se dentro da api existir o indice "sub" ele irá repetir os parametro acima e continuará de forma recursiva.

**Exemplo:**\
```
"map": {
  "api": {
    "class": "Application\\APIs\\API",
    "sub": {
      "login": {
        "class": "Application\\APIs\\Login"
      },
      "usuarios": {
        "class": "Application\\APIs\\Usuarios"
      },
      "error": {
        "class": "Application\\APIs\\Error",
        "main": true
      }
    },
    "main": true
  }
}
```

Se a URL for "http://www.site.com/api/usuarios" ou "http://www.site.com/usuarios" irá chamar a classe "Application/APIs/API"
e a partir da classe API no PHP você poderá chamar a classe "Application/APIs/Usuarios"

## Includes no manifest
O arquivo que for chamado deve esta exatamente como ele seria se estivesse no principal.

**Exemplo:**\
_manifest.json_
```
...
"minha_db": "include>>db_principal.json",
...
```

_db_principal.json_
```
{
  "drive": "mysql",
  "host": "",
  "user": "",
  "pass": "",
  "db": ""
}
```

ou

_manifest.json_
```
...
"data": {
  "name": "Projeto",
  "version": "include>>versao.json"
},
...
```

_versao.json_
```
"1.0"
```
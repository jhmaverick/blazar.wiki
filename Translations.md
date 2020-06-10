O Blazar utiliza a biblioteca de tradução do symphony.

**Documentação Symfony Translation:** https://symfony.com/doc/4.1/components/translation/usage.html

A instância do tradutor está disponível através da global "translator" e o método de tradução pode ser chamado de 2 maneiras:
```php
echo __('Hello %name%', ['%name%' => 'João']);
```
ou
```php
echo $GLOBALS['translator']->trans('Hello %name%', ['%name%' => 'João']);
```

## Idioma padrão

Por padrão, a localidade utilizada será o primeiro idioma válido encontrado em `$_SERVER['HTTP_ACCEPT_LANGUAGE']`.\
O idioma pode ser alterado através do cookie "locale" ou da constante "APP_LOCALE", sendo que o cookie terá prioridade caso os 2 estejam definidos.

Os hífens encontrados nas localidades do "HTTP_ACCEPT_LANGUAGE" serão substituídos por underlines. 


## Diretório das traduções:

As traduções devem ser adicionadas no diretório "translations" na raiz do projeto.

```
/translations/en.php
/translations/pt_BR.php
```

Exemplo do conteúdo:
```php
<?php
return [
    'Hello %name%' => 'Olá %name%',
    'user' => 'Usuário',
];
```

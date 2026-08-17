# Onergize Energy — versão PHP e JavaScript

Versão independente do site institucional, preparada para hospedagens tradicionais com PHP.

## Arquivos

- `index.php`: página principal e conteúdo.
- `assets/style.css`: layout, cores e responsividade.
- `assets/script.js`: menu móvel e interações.
- `assets/brand/`: logotipo oficial com transparência.

## Requisitos

- PHP 7.4 ou superior.
- Servidor Apache, Nginx ou hospedagem compartilhada com PHP.

## Teste local

No diretório do projeto, execute:

```bash
php -S localhost:8080
```

Depois, acesse `http://localhost:8080`.

## Publicação

Envie todo o conteúdo da pasta para o diretório público da hospedagem, normalmente `public_html`, `www` ou `htdocs`. O arquivo `index.php` deve permanecer na raiz.

## Antes de publicar

- Confirmar o e-mail `contact@onergize.com.br`.
- Conectar o domínio oficial.
- Adicionar política de privacidade e cookies, quando aplicável.
- Configurar formulário de contato, caso seja necessário receber mensagens além do link de e-mail.

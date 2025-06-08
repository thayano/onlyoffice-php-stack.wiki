Welcome to the onlyoffice-php-stack wiki!

# Arquitetura e Fluxo de Trabalho

O fluxo de trabalho da integração ocorre da seguinte forma:

1. O usuário acessa a página `index.php` em seu navegador.
2. Ele clica no link de um documento para editá-lo.
3. O JavaScript no frontend faz uma chamada `fetch` para o endpoint `api_config.php` no backend.
4. O `api_config.php` gera um objeto de configuração contendo:
   - a URL do documento,
   - a URL de callback,
   - as permissões do usuário e
   - o idioma.
5. Este objeto de configuração é assinado e transformado em um token JWT seguro.
6. O backend responde à chamada `fetch` com a configuração completa em formato JSON, incluindo o token.
7. O JavaScript no frontend recebe a configuração e inicializa o Editor **ONLYOFFICE** em uma `<div>` designada, passando o objeto de configuração.
8. O Editor **ONLYOFFICE**, executando no navegador, usa a `document.url` da configuração para solicitar o arquivo do servidor PHP (através do `download.php`).  
   Essa comunicação ocorre pela rede interna do Docker (usando o endereço `http://meu-app-php/...`).
9. Quando o usuário salva o documento, o **ONLYOFFICE Document Server** processa as alterações e faz uma requisição `POST` para a `callbackUrl` (`save.php`).  
   Essa chamada também ocorre pela rede interna do Docker.
10. O script `save.php`:
    - valida o token JWT recebido,
    - baixa o arquivo atualizado da URL temporária fornecida pelo ONLYOFFICE,
    - corrige a URL para funcionar na rede interna e,
    - finalmente, sobrescreve o arquivo original no servidor.


Repositório: https://github.com/thayano/onlyoffice-php-stack.git
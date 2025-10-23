Para utilizar o MiSSL é muito fácil, é só seguir o passo a passo abaixo:

**Permissão de Execução**

`chmod +x missl`

**Executar**

`./missl`

**Comandos**

* Digite 1 para iniciar o servidor Apache
* Digite 2 para iniciar o servidor MariaDB
* Digite 3 pra reiniciar o servidor Apache
* Digite 4 para reiniciar o servidor MariaDB
* Digite 5 para parar o servidor Apache
* Digite 6 para parar o servidor MariaDB

**Criar Subdomínio**

Para a criação dos subdomínios é necessário ter ajustado as configurações do Apache para apontar para /home/nomedeusuario/

* Digite 7 para criar um subdomínio
* Digite o nome da pasta aonde se encontra o nome do seu subdomínio, exemplo: meusprojetos
* Digite o nome do subdomínio, exemplo: meusubdominio

**Remover Subdomínio**

* Digite 8 para remover um subdomínio
* Digite o nome do seu subdomínio, exemplo: meusubdominio

**Certificado SSL no Chromium**

* Digite 9 para listar todos os certificados ativos no Chromium
* Digite 10 para ativar um certificado no Chromium, digite o nome do subdomínio, exemplo: meusubdominio
* Digite 11 para remover um certificado no Chromium, digite o nome do subdomínio, exemplo: meusubdominio

Para sair do script é só digitar 12.

**Atualizações**

Para verificar novas atualizações, sempre acesse o releases do Repositório MiSSL.
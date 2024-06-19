# Mkdocs
Nesse tópico faremos um mini tutorial de como configurar e criar e documentar usando MkDocs

Primeiro comando: Este comando instala o MkDocs e vários temas adicionais para a criação de documentação
![instalando-mkdocs](https://github.com/rodrigocastrro/mkdocs/assets/95051352/34952075-4dfd-46eb-bd71-2229205db61d)

O comando a seguir cria um novo projeto de documentação com MkDocs
![novosite-mkdocs](https://github.com/rodrigocastrro/mkdocs/assets/95051352/7137297d-fcf1-4b0a-9098-e44ea4bba619)


O comando a seguir abre o arquivo de configuração do MkDocs no editor de texto Nano. MkDocs.yml: Arquivo de configuração do MkDocs onde você pode definir a estrutura do site, temas, e outras configurações.
![alterarlayout-mkdocs](https://github.com/rodrigocastrro/mkdocs/assets/95051352/3c3b9ce8-d64e-4d36-a0dc-a9af456edc1b)


O comando a seguir inicia um servidor local do MkDocs, disponibilizando a documentação em um endereço IP específico e uma porta definida:
![testarsite-mkdocs](https://github.com/rodrigocastrro/mkdocs/assets/95051352/1a95d02d-12cb-404d-ab2f-84126153fad1)


O comando a seguir gera a versão estática da documentação do projeto MkDocs e constrói a documentação em arquivos HTML estáticos, armazenando-os na pasta site do projeto.

![build](https://github.com/rodrigocastrro/mkdocs/assets/95051352/0096a9d8-c7e9-4e4d-b529-a78aa67d5c10)

Pronto, agora basta você copiar para o seu servidor Apache com o comando cp -R site /var/www/html/ que você terá uma página HTML estática criada pelo MkDocs.


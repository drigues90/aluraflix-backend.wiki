# Heroku deploy

com heroku cli instalada, executar: 

1. heroku login
2. heroku container:login (docker daemon precisa estar rodando)
3. heroku container:push web -a aluraflix-backend-challenge (para buildar a img e enviar para registry do heroku, rodar o comando dentro do path do Dockerfile)
4. heroku container:release web -a aluraflix-backend-challenge (para publicar a nova versao)
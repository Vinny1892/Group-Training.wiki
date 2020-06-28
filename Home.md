# WIKI GROUP TRAINING

##  Primeiros Passos
 - abrir navegador em localhost:8080 ou no dominio previamente configurado
 - preencher formulário de cadastro do administrador
 - no menu  superior direito, clicar no botão painel
 - no menu lateral clicar no botao modalidade e preencher o formulario e  criar as modalidades
 - (Opcional) no menu lateral acessar botao categoria e preencher o formulario e criar as categorias
 - A partir deste momento só os usuarios se cadastrarem e criarem suas salas nas devidas modalidades






## Em caso de erro na instalação do software 
 - Excluir a pasta redis-data
 - No terminal executar o comando ``` docker-compose  exec php artisan migrate:refresh ```
 - No terminal executar o comando  ``` docker-compose down  && docker-compose up```
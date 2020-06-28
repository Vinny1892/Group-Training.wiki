# WIKI GROUP TRAINING

##Instalação
 - abrir navegador em localhost:8080
 - preencher formulário de cadastro do administrador
 - no canto superior direito, clicar no botão painel
 - no canto clicar no botao modalidade e criar os formulario
 - (Opcional) acessar botao categoriae, e criar as categorias






## Em caso de erro na instalação do software 
 - Excluir a pasta redis-data
 - No terminal executar o comando ``` docker-compose  exec php artisan migrate:refresh ```
 - No terminal executar o comando  ``` docker-compose down  && docker-compose up```
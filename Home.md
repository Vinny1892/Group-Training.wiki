# WIKI GROUP TRAINING

##  Primeiros Passos
 - abrir navegador em localhost:8080 ou no dominio previamente cadastrado;
 - preencher formulário de cadastro do administrador;
 - no menu  superior direito, clicar no botão painel, para acessar o painel de administração;
 - no menu lateral do painel, clicar no botão modalidade e preencher o formulá criando modalidade;
 - (Opcional) no menu lateral do painel, acessar botão de categoria e preencher o formulário criando categoria;
 - A partir deste momento, os usuários podem se cadastrar e criarem suas salas nas devidas modalidades já cadastradas pelo administrador.
.

.

## Em caso de erro na instalação do software 
 - Excluir a pasta redis-data
 - No terminal executar o comando ``` docker-compose  exec php artisan migrate:refresh ```
 - No terminal executar o comando  ``` docker-compose down  && docker-compose up```
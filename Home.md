## Configuração do Projeto - Laravel

**Clonar Projeto:**  
_git clone https://github.com/brunogomesifrn/fic_laravel.git_


**Comandos Laravel para Configurar projeto localmente:**  
_cd fic_laravel_  
_composer install_  
_copy .env.example .env_  
_php artisan key:generate_   


**Criar Banco de Dados no phpmyadmin:**  
_fic_laravel_   


**Configurar Banco de Dados no .env**  
_DB_CONNECTION=mysql_  
_DB_HOST=127.0.0.1_  
_DB_PORT=3306_  
_DB_DATABASE=fic_laravel_  
_DB_USERNAME=root_  
_DB_PASSWORD=_  

**Configurar arquivo config/database.php:**  
_'charset' => 'utf8',_  
_'collation' => 'utf8_unicode_ci',_  

**Executar comando para gerar banco de dados:**  
_php artisan migrate_  

**Executar comando para configurar armazenamento de arquivos:**  
_php artisan storage:link_  

**Executar os seeds para popular o banco:**  
_php artisan db:seed_

**Iniciar Servidor:**  
_php artisan serve_  

**Testar no navegador:**  
__http://localhost:8000__
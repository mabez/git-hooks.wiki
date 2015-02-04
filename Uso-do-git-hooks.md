* Clone o respositório 

$ `git clone git clone git://github.com/mabez/git-hooks.git`

* Coloque o script "pre-commit" na pasta .git/hooks 

$ `cp git-hooks/phpcs-pre-commit/pre-commit $pastaRepositorio/.git/hooks/`

* Coloque o arquivo de configuração "config" no mesmo diretório que o script "pre-commit" e
  edite conforme seus requisitos

$ `cp git-hooks/phpcs-pre-commit/config $pastaRepositorio/.git/hooks/`

* Certifique-se de que o script é executável. 

$ `chmod 755 $pastaRepositorio/.git/hooks/pre-commit`

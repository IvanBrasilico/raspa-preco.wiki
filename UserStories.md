# 1 Gerenciar fontes

Como um pesquisador, preciso cadastrar e atualizar sites que serão fontes de pesquisa. Os sites terão uma URL de pesquisa, nome do campo para pesquisar, e nomes de parâmetros adicionais de refinamento de pesquisa, como categoria. O site cadastrado, alimentado com estes parâmetros, permitirá mostrar como acessar a pesquisa.

### Teste unitário:

Adicionado um site, checar se é possível montar uma URL válida alimentando seus parâmetros. --> Esta responsabilidade será assumida pela classe Scraper, que recebe uma lista de Sites e de Produtos.

site_scraper_test.py

### Teste de integração:

Acessar a URL gerada e checar se retorna HTML válido, código 200, e se consegue trazer os campos necessários para a entidade ProdutoPesquisado --> Idem, feito na classe Scraper e seus testes - classe requests cuida dessa parte.

site_scraper_hot_t.py

# 2 Gerenciar procedimentos

Os dossiês conterão uma pesquisa de uma lista de produtos, agrupados por procedimento. Assim, como pesquisador, preciso registrar um procedimento e vincular uma lista de produtos a pesquisar.

### Teste unitário:

a definir 

# 3 Cadastrar produto declarado

Como pesquisador, em um procedimento, cadastrar uma lista de produtos com descrição e número. Deve ser possível vincular cada produto a uma categoria, por site.

### Teste unitário:

a definir

# 4 Realizar pesquisa

Como pesquisador, escolho um procedimento e inicio pesquisa. O resultado da pesquisa será:

1. Uma tabela(fonte) por site pesquisado e produto, com 12 produtos encontrados que estejam mais próximos à média de preços deste site para os parâmetros. A tabela deve conter a foto do produto, descrição curta, descrição longa, preço e URL do produto.

2. Uma tabela resumo, com a descrição do produto original pesquisado na primeira coluna, seu preço na segunda, o preço por site nas colunas, a média dos sites e a razão entre um e outro, percentualmente. Os sites poderão ser agrupados por categorias: Atacado e Varejo e País.

### Teste unitário:
Salvar(mock) uma página local com resultado conhecido, rodar procedimento fixo e comparar com resultado conhecido.

# 5 Refinar pesquisa

Como pesquisador, poderei excluir da pesquisa (4) resultados que não correspondam ao produto pesquisado. Poderei também excluir produtos completamente, para incluir em nova pesquisa refinada após melhorar os parâmetros de pesquisa

### Teste unitário/funcional/integração
a definir

Obs:Implementar via WebTest e FlaskTest

# 6 Gerar dossiê

Ao final das pesquisas, como pesquisador, preciso que o sistema gere um PDF com as tabelas 2, e 1, por ordem de produto definida por um número do produto. Além disso, posso selecionar um ou mais produtos das tabelas 1 para terem sua página WEB impressa no final do dossiê.

# 7 Pesquisar base histórica

Como pesquisador, preciso ter opção de acessar a base histórica e reaproveitar dossiês montados, por produto.



## Testes de modelo e API 

models_test.py -> Deve testar as operações básicas previstas pelo modelo de dados em um banco na memória, acessando diretamente as classes persistentes. Necessário atualizar sempre que modelo for atualizado.


rest_test.py -> Deve testar as operações básicas previstas pelo modelo de dados e pela interface web em um banco na memória, acessando a API (Usar método flask app.test_client()). Necessário atualizar sempre que modelo for atualizado.
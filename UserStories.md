# 1 Gerenciar fontes

Como um pesquisador, preciso cadastrar e atualizar sites que serão fontes de pesquisa. Os sites terão uma URL de pesquisa, nome do campo para pesquisar, e nomes de parâmetros adicionais de refinamento de pesquisa, como categoria. O site cadastrado, alimentado com estes parâmetros, permitirá mostrar como acessar a pesquisa.

### Teste unitário:

Adicionado um site, checar se é possível montar uma URL válida alimentando seus parâmetros.

### Teste funcional:

Acessar a URL gerada e checar se é HTML válido, código 200

# 2 Gerenciar procedimentos

Os dossiês conterão uma pesquisa de uma lista de produtos, agrupados por procedimento. Assim, como pesquisador, preciso registrar um procedimento e vincular uma lista de produtos a pesquisar.

### Teste unitário:

a definir 

# 3 Cadastrar produto declarado

Em um procedimento, cadastrar descrição,  

# 4 Realizar pesquisa

Como pesquisador, escolho um procedimento e inicio pesquisa. O resultado da pesquisa será:

1. Uma tabela(fonte) por site pesquisado e produto, com 12 produtos encontrados que estejam mais próximos à média de preços deste site para os parâmetros. A tabela deve conter a foto do produto, descrição curta, descrição longa e preço.

2. Uma tabela resumo, com o produto original pesquisado

### Teste unitário:
Salvar(mock) uma página local com resultado conhecido, rodar procedimento fixo e comparar com resultado conhecido.

# 5 Refinar pesquisa

Como pesquisador, poderei excluir da pesquisa (4

# 6 Gerar dossiê
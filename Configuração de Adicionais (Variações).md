# Configuração de Adicionais (Variações)

---

:::info
**TL;DR:**

Os Adicionais (variações) permitem personalizar produtos e são gerenciados por "grupos de adicionais". Para acessá-los, vá em Painel Lojista > Produtos > Gerenciar Produtos > Editar Produto > Adicionais (variações). Um grupo de adicional tem Nome, Escolha mínima/máxima, Cálculo de preço (maior, menor, média, soma total, incremental) e pode ser vinculado a uma opção de produto. Existem Adicionais Avulsos (para um produto específico) e Adicionais Globais (reutilizáveis em vários produtos). Para gerenciar os globais, você cria Categorias para organizá-los e, dentro de cada Grupo de Adicionais, pode filtrar, adicionar, editar, apagar, expandir e gerenciar os adicionais individuais (adicionar, mover, editar preço, excluir).
:::

---

# Como chegar?

1.  Abrir menu lateral;
2.  Abrir dropdown de “Produtos”;
3.  Selecionar “Gerenciar Produtos”;
4.  Selecionar “Editar” em algum produto;
5.  Selecionar “Adicionais (variações)”.

# Adicionais

> Acesse pelo link: https://parceiro.pede.ai/produtos/gerenciar-produtos

Os adicionais são itens que personalizam ou incrementam um produto. Esses itens sempre aparecem dentro de um produto para serem adicionados:

![](files/0199f2b1-337e-7cc0-bee2-6685ead6f292/a5c41905-b47a-4028-8a55-4c7a2c21d74a.jpg)

Um grupo de adicionais é um conjunto de itens que poderão ser adicionados a um produto. Ou seja, o lojista configura um grupo e adiciona seus itens em seguida.

![](files/0199f2b1-9f26-7cc0-bee2-680209fa1be9/9dfd99e9-9f38-44ef-8b03-461f03dfc85a.png)

Exemplo:

- Molhos ← Grupo de adicionais
    - Shoyu ← Adicional
    - Catchup ← Adicional
    - Barbecue ← Adicional

Cada grupo de adicional contém as seguintes informações:

- Nome;
- Escolha mínima;
- Escolha máxima;
- Cálculo do preço;

## Configurações do grupo de adicionais

![](files/0199f2b1-edb7-7cc0-bee2-7506340309b4/f7bd11d2-d0ac-4244-9d9b-a030e2f166c2.png)

### Nome

Deve ser o nome do conjunto de itens que podem ser adicionados ao produto.

### Escolha mínima e máxima

Delimita a quantidade de adicionais de um grupo que o cliente pode escolher.

| Escolha Mínima | Escolha Máxima | Obrigatório | Comportamento |
| --- | --- | --- | --- |
| 0   | 0   | Não | O cliente pode adicionar quantos adicionais quiser |
| 0   | X   | Não | O cliente pode escolher até X adicionais |
| Y   | 0   | Sim | O cliente deve escolher pelo menos Y adicionais sem limite máximo |
| Y   | X   | Sim | O cliente deve escolher entre Y e X adicionais |

### Cálculo de preço

O cálculo de preço define como o valor dos adicionais de um grupo irá ser incrementado ao preço do produto escolhido.

| Forma de cálculo | Comportamento |
| --- | --- |
| Maior preço | Adiciona-se o **maior** valor dos adicionais selecionados do grupo ao preço do produto |
| Menor preço | Adiciona-se o **menor** valor dos adicionais selecionados do grupo ao preço do produto |
| Média de preços | Calcula-se a média dos valores dos adicionais selecionados do grupo e adiciona-se ao preço do produto |
| Soma total | Soma-se os valores dos adicionais escolhidos do grupo e adiciona-se ao preço do produto |
| Incremental | Incrementa-se o valor de cada adicional do grupo ao valor do produto. Se diferencia do “Soma total“ ao permitir selecionar vários do mesmo adicional. |

### Vincular opção (tamanho)

Caso o grupo de adicionais deva ser exibido apenas para uma opção do produto, podemos escolher a qual opção vincular. Assim o cliente só poderá escolher desses adicionais quando tiver selecionado a opção do produto a qual ele está vinculado.

## Tipos de adicionais

O adicional sempre aparece dentro de um produto. Existem dois tipos de adicionais: Adicionais avulsos e globais.

![](files/0199f2b2-aca7-7cc0-bee2-7f1d602d5a65/78d6064b-19a9-42ed-8f6f-e765bb64432c.png)

### Grupo de adicionais avulsos

Os adicionais avulsos são criados dentro de um único produto. Assim, nenhum outro produto poderá reutilizar desse adicional.

A criação de um adicional avulso deve ser feita a partir da página de configuração de um produto. Então ao editar ou criar um produto, você poderá acessar a aba “Adicionais (variações)“. Essa aba fica disponível após salvar as informações básicas de um produto.

1.  Acesse a página de produtos;
2.  Escolha criar/editar um produto;
3.  Abra a aba “Adicionais (variações)“;
4.  Adicionar grupo de adicionais;
5.  Selecione a opção “Adicionais avulsos“;
6.  Preencha as configurações dos adicionais.
7.  Caso deseje, escolha a qual opção do produto vincular o adicional;
8.  Clique em “Adicionar Adicional”. Caso se arrependa, basta apertar no 'X’ no canto superior direito ou em “Cancelar”.

### Grupo de adicionais globais

São criados para serem reutilizados em diversos produtos. Poder ser reutilizado por outros produtos.

> Para selecionar um grupo de adicionais global, você precisa cadastrar pelo menos um grupo de adicional previamente.

1.  Selecione o Grupo de adicionais global;![](files/0199f2b3-9d0d-7cc0-bee2-81d7a605e897/e718ac94-64d2-4340-89bb-eca2b499bac4.png)
2.  Caso deseje, escolha a qual opção do produto vincular o adicional;
3.  Clique em “Adicionar Adicional”. Caso se arrependa, basta apertar no 'X’ no canto superior direito ou em “Cancelar”.

Ao desativar um adicional global, os produtos que os contêm continuam disponíveis, mas o adicional é ocultado.

# Gerenciar grupos de adicionais globais

> Acesse pelo link: https://parceiro.pede.ai/produtos/adicionais

## Categorias

Nas Categorias, você irá agrupar seus grupos de adicionais, garantindo que sua loja fique organizada para você.

### Adicionar categoria

1.  Clique em “Adicionar categoria”. Um slider será aberto para que você coloque as informações da categoria;![](files/0199f2b8-28fa-7cc0-bee2-8e233543616f/27e38bde-62f8-4465-9848-1ee08d96e480.png)
2.  Defina o Nome da categoria (Ex.: Pizza, Cachorro-quente…);
3.  Clique em “Salvar”. Caso se arrependa, basta apertar no 'X’ no canto superior direito.

### Editar categoria

1.  Clique em “Editar” nos 3 pontos do lado do nome da categoria que você deseja atualizar. Um slider será aberto para que você edite as informações da categoria;![](files/0199f2b8-8766-7cc0-bee2-94e878891cb9/da1bceb6-7997-401e-8aba-493415c84347.png)
2.  Altere as informações que desejar.![](files/0199f2b8-f033-7cc0-bee2-99c3211780f8/829942e0-2985-4d5d-a04f-4935a03734e7.png)
3.  Clique em “Salvar alterações”. Caso se arrependa, basta apertar no 'X’ no canto superior direito.

### Excluir categoria

1.  Clique em “Excluir” nos 3 pontos do lado do nome da categoria que você deseja excluir.![](files/0199f2b9-68f8-7cc0-bee2-a0b82d2823a7/eb7b47a5-d6a0-4eec-8cfd-50a82706e4e8.png)
2.  Confirme em “Excluir”. Caso se arrependa, “Cancelar”.

![](files/0199f2b9-9a61-7cc0-bee2-aa2fda375059/5ee0d59b-913f-489f-bb9a-3020c16c5785.png)

## Grupo de Adicionais

Nos Grupos de Adicionais, você irá cadastrar seus grupos de adicionais para colocar adicionais dentro. Os grupos de adicionais são os itens extras dos produtos que serão vendidos aos clientes, portanto, ficarão visíveis no app.

> Para adicionar um grupo de adicional, é necessário que você crie pelo menos uma categoria, pois os grupos de adicionais precisam ficar agrupados em categorias.

> Só é possível filtrar, adicionar, editar, apagar, expandir um grupo de adicional e adicionar mover, editar preço e excluir um adicional dentro de um grupo de adicional em uma categoria previamente selecionada. A categoria selecionada fica com um detalhe laranja.

### Filtrar grupo de adicionais

1.  Digite o nome do grupo de categoria de interesse. Automaticamente, será feita a busca entre os grupos de adicionais já cadastrados.

![](files/0199f2bb-1d0e-7cc0-bee2-b7196131ce41/48891566-8729-4d99-995f-afd59ebe6649.png)

### Adicionar grupo de adicionais

1.  Clique em “Novo grupo de adicionais”. Um slider será aberto para que você coloque as informações do grupo de adicional;![](files/0199f2bb-88b2-7cc0-bee2-b991981a1ad4/c276b1fd-f0be-405a-af17-613eafedba01.png)
2.  Defina o Nome do grupo de adicional;
3.  Defina a Escolha mínima e Escolha máxima do grupo de adicional:

| Escolha Mínima | Escolha Máxima | Obrigatório | Comportamento |
| --- | --- | --- | --- |
| 0   | X   | Não | O cliente pode escolher até X adicionais. |
| Y   | X   | Sim | O cliente deve escolher entre Y e X adicionais, sendo Y menor que X. |

4.  Defina o Cálculo do preço do grupo de adicional:

| Forma de cálculo | Comportamento |
| --- | --- |
| Maior preço | Adiciona-se o **maior** valor dos adicionais selecionados do grupo ao preço do produto |
| Menor preço | Adiciona-se o **menor** valor dos adicionais selecionados do grupo ao preço do produto |
| Média de preços | Calcula-se a média dos valores dos adicionais selecionados do grupo e adiciona-se ao preço do produto |
| Soma total | Soma-se os valores dos adicionais escolhidos do grupo e adiciona-se ao preço do produto |
| Incremental | Incrementa-se o valor de cada adicional do grupo ao valor do produto. Se diferencia do “Soma total“ ao permitir selecionar vários do mesmo adicional. |

5.  Defina o Status do grupo de adicional:

1.  **Ativo**  
    O grupo de adicional ficará visível para o cliente. Representa o grupo de adicional que está disponível e você quer que seja comercializado.
2.  **Em falta**  
    O grupo de adicional ficará INvisível para o cliente. Representa o grupo de adicional que está em falta e você não consegue comercializar.
3.  **Oculto**  
    O grupo de adicional ficará INvisível para o cliente. Representa o grupo de adicional que você não quer comercializar.

7.  Clique em “Salvar”. Caso se arrependa, basta apertar no 'X’ no canto superior direito.

### Editar grupo de adicionais

1.  Clique em “Editar” nos 3 pontos do grupo de adicionais que você deseja atualizar. Um slider será aberto para que você edite as informações do grupo de adicionais;![](files/0199f2bc-abb3-7cc0-bee2-c73724d235de/92159e44-fe50-4cc9-89c0-fa5233a3b96b.png)
2.  Altere as informações que desejar. Vale ressaltar que você pode mudar todos os dados do grupo de adicionais sempre que quiser, mas saiba que vai refletir no app do cliente;![](files/0199f2bd-1f07-7cc0-bee2-dd3338ece922/cb26c4a5-fff1-4aaf-9c77-1149ff8573e8.png)
3.  Clique em “Salvar”. Caso se arrependa, basta apertar no 'X’ no canto superior direito.

### Apagar grupo de adicionais

1.  Clique em “Apagar” nos 3 pontos do grupo de adicionais que você deseja apagar.![](files/0199f2be-1943-7cc0-bee2-e4f3642ead86/b0d230cc-e7cc-4487-ba93-3fbfdec40eb1.png)
2.  Confirme em “Excluir”. Caso se arrependa, “Cancelar”.

![](files/0199f2be-5297-7cc0-bee2-ecb966104530/4a0c152f-9856-454e-beee-7ea412c3bd0e.png)

### Expandir grupo de adicionais

1.  Clique em no ícone do grupo de adicionais que você deseja expandir. Um dropdown será aberto para que você veja as informações dos adicionais dentro do grupo de adicionais.

![](files/0199f2be-bdb8-7cc0-bee2-f4f524d1f77a/0183c037-bc1d-41cf-bb88-90edbb97214f.png)![](files/0199f2be-ec7a-7cc0-bee2-f9d248e147b1/f42c32f3-a855-4a71-9a50-1f5bd2a865b4.png)

### Adicionar novo adicional

1.  Clique em “+ Novo adicional” dentro do grupo de adicional que você deseja adicionar. Um slider será aberto para que você coloque as informações do adicional;![](files/0199f2bf-390e-7cc0-bee3-069b3b7b4f01/ff0fea68-7364-4bcc-bf64-f06c1d1a557c.png)
2.  Selecione componente do estoque ou faça você mesmo:

1.  **Selecione componente do estoque**  
    Selecione componente cadastrado previamente no estoque. É necessário ter pelo menos um componente cadastrado. Ao escolher essa opção o Nome do adicional fica bloqueado para edição.
2.  **Faça você mesmo**  
    Ignore a seleção e defina o Nome do adicional.

3.  Defina a Descrição do adicional (opcional).
4.  Defina o Preço do adicional (opcional).
5.  Selecione a Foto do adicional (opcional).
6.  Clique em “Salvar”. Caso se arrependa, basta apertar no 'X’ no canto superior direito.

![](files/0199f2bf-c1b1-7cc0-bee3-1579dfebde93/37dee650-4f92-43d9-b716-2151d899009b.png)![](files/0199f2c0-174f-7cc0-bee3-1a544a778319/66bd8008-c9d5-44ab-9528-ea48e79e7599.png)

> Para verificar se funcionou, adicione este grupo de adicionais global em um produto.

### Mover adicional

1.  Segure o ícone e mova para a posição que desejar. Vai refletir no app do cliente na descrição do produto.

![](files/0199f2c0-ac25-7cc0-bee3-263536671dd5/bc12a5ba-ff39-4a4b-9006-02e285032987.png)![](files/0199f2c0-da6f-7cc0-bee3-2a25e08a686f/eb0e0db0-348d-4bbd-a711-2b3c17ab5d53.png)

### Editar preço de adicional

1.  Clique no botão que está localizado após o preço. O campo de preço ficará disponível para edição:![](files/0199f2c1-62fa-7cc0-bee3-345c63eda0d0/c385e962-4e6b-425a-8f44-91db3f4bb891.png)
2.  Defina o Preço do adicional;
3.  Para salvar, clique no ícone verde. Caso se arrependa, basta apertar no ícone vermelho.

### Excluir adicional

1.  Clique no ícone do adicional que você deseja excluir.![](files/0199f2c2-1c6b-7cc0-bee3-3c6b80479b18/3ea7d95e-9719-4769-9840-2240d69de229.png)
2.  Confirme em “Excluir”. Caso se arrependa, “Cancelar”.![](files/0199f2c2-491e-7cc0-bee3-41813f34a8b8/79ad245b-3ec3-4431-82e6-9fa3144f3bd2.png)
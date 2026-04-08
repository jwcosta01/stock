# Especificações do Projeto

<span style="color:red">Pré-requisitos: <a href="01-Documentação de Contexto.md"> Documentação de Contexto</a></span>

Definição do problema e ideia de solução a partir da perspectiva do usuário. 

## Usuários

| Tipo de Usuário | Descrição | Responsabilidades |
|----------------|-----------|-------------------|
| **Caixa** | Funcionário responsável pelo atendimento direto ao cliente no ponto de venda da HT Bebidas. | Registrar vendas, cadastrar clientes, emitir comprovantes de venda. O estoque é atualizado automaticamente ao registrar uma venda. |
| **Gerente** | Proprietário ou responsável pela gestão do estoque e dos produtos da adega. | Cadastrar, editar e excluir produtos (bebidas), consultar o estoque disponível, registrar entradas de produtos e visualizar relatórios de estoque. |

## Arquitetura e Tecnologias

O sistema **Drink Stock** é desenvolvido como uma aplicação web responsiva, sem módulo de backend separado, utilizando as seguintes tecnologias:

- **Frontend:** HTML5, CSS3, JavaScript
- **Banco de Dados:** Banco de dados relacional com as tabelas `categoria`, `produto` e `movimentacao_estoque`
- **Hospedagem:** Plataforma de hospedagem gratuita (a definir pela equipe)
- **Controle de Versão:** Git / GitHub

A arquitetura é baseada em uma aplicação cliente (front-end) que se comunica diretamente com o banco de dados, sem camada de servidor intermediária, conforme restrição do projeto.

## Project Model Canvas

O Project Model Canvas abaixo foi elaborado com base no microfundamento de Empreendedorismo e Inovação, descrevendo a proposta de valor, objetivos, equipe, riscos e entregas do projeto Drink Stock para o parceiro **HT Bebidas** (Pampulha, Belo Horizonte).

> O arquivo `Project-Model-Canvas.html` nesta pasta contém o canvas completo e interativo. Abra no navegador, use Ctrl+P para exportar como PDF e insira a imagem abaixo.

_(Inserir imagem do Project Model Canvas aqui)_

## Requisitos:

A técnica de priorização utilizada foi o método MoSCoW, que classifica os requisitos conforme sua importância para o sucesso do sistema. Os requisitos foram avaliados com base no impacto no objetivo principal do projeto, na dependência entre funcionalidades e no valor entregue ao usuário. Requisitos essenciais para o funcionamento básico do sistema foram classificados como Alta prioridade (Must Have), requisitos importantes, mas não críticos, como Média prioridade (Should Have), e requisitos desejáveis foram considerados Baixa prioridade (Could Have). Essa abordagem permitiu definir uma ordem de implementação clara e focada no Produto Mínimo Viável.

### Requisitos Funcionais:

| ID     | Descrição do Requisito                                         | Prioridade | Etapa   | Responsável               | Complexidade |
|--------|------------------------------------------------------------------|------------|---------|---------------------------|--------------|
| RF-001 | Permitir o cadastro de bebidas no sistema                        | ALTA       | Etapa 1 | Equipe de Desenvolvimento | Baixa        |
| RF-002 | Permitir a edição das informações de uma bebida cadastrada       | ALTA       | Etapa 1 | Equipe de Desenvolvimento | Baixa        |
| RF-003 | Permitir a exclusão de bebidas do estoque                        | MÉDIA      | Etapa 1 | Equipe de Desenvolvimento | Baixa        |
| RF-004 | Permitir a visualização da lista de bebidas cadastradas          | ALTA       | Etapa 1 | Equipe de Desenvolvimento | Baixa        |
| RF-005 | Registrar entrada de bebidas no estoque                          | ALTA       | Etapa 2 | Equipe de Desenvolvimento | Média        |
| RF-006 | Registrar saída de bebidas do estoque                            | ALTA       | Etapa 2 | Equipe de Desenvolvimento | Média        |
| RF-007 | Exibir a quantidade disponível de cada bebida                    | ALTA       | Etapa 1 | Equipe de Desenvolvimento | Baixa        |
| RF-008 | Emitir um relatório simples do estoque atual                     | MÉDIA      | Etapa 2 | Equipe de Desenvolvimento | Média        | 

### Requisitos não Funcionais:

| ID      | Descrição do Requisito                                                     | Prioridade |
|---------|----------------------------------------------------------------------------|------------|
| RNF-001 | O sistema deve ser responsivo e funcionar em computadores e celulares      | ALTA       |
| RNF-002 | O sistema deve apresentar interface simples e intuitiva                    | ALTA       |
| RNF-003 | O sistema deve responder às ações do usuário em até 3 segundos             | MÉDIA      |
| RNF-004 | O sistema deve armazenar os dados de forma persistente                     | ALTA       |
| RNF-005 | O sistema deve permitir acesso apenas a usuários autorizados               | MÉDIA      |

Com base nas Histórias de Usuário, enumere os requisitos da sua solução. Classifique esses requisitos em dois grupos:

- [Requisitos Funcionais
 (RF)](https://pt.wikipedia.org/wiki/Requisito_funcional):
 correspondem a uma funcionalidade que deve estar presente na
  plataforma (ex: cadastro de usuário).
- [Requisitos Não Funcionais
  (RNF)](https://pt.wikipedia.org/wiki/Requisito_n%C3%A3o_funcional):
  correspondem a uma característica técnica, seja de usabilidade,
  desempenho, confiabilidade, segurança ou outro (ex: suporte a
  dispositivos iOS e Android).
Lembre-se que cada requisito deve corresponder à uma e somente uma
característica alvo da sua solução. Além disso, certifique-se de que
todos os aspectos capturados nas Histórias de Usuário foram cobertos.

## Restrições

O projeto está restrito pelos itens apresentados na tabela a seguir.

|ID| Restrição                                             |
|--|-------------------------------------------------------|
|01| O projeto deverá ser entregue até o final do semestre |
|02| Não pode ser desenvolvido um módulo de backend        |

Enumere as restrições à sua solução. Lembre-se de que as restrições geralmente limitam a solução candidata.

> **Links Úteis**:
> - [O que são Requisitos Funcionais e Requisitos Não Funcionais?](https://codificar.com.br/requisitos-funcionais-nao-funcionais/)
> - [O que são requisitos funcionais e requisitos não funcionais?](https://analisederequisitos.com.br/requisitos-funcionais-e-requisitos-nao-funcionais-o-que-sao/)

## Diagrama de Caso de Uso

 [Diagrama de Casos de Uso](https://lucid.app/lucidchart/96724c7c-4fe6-4e8f-9e3b-44f9a7e02415/edit?invitationId=inv_deccf622-4575-471a-8856-3e287ac187d9)
 <img width="807" height="508" alt="image" src="https://github.com/user-attachments/assets/791413c8-7606-4029-b50f-acfd26619290" />



# Modelo da Base de Dados – Drink Stock

## Tipo de Banco de Dados

Para o sistema **Drink Stock**, foi escolhido utilizar um **banco de dados relacional**, pois esse modelo permite organizar os dados em tabelas estruturadas e definir relacionamentos entre elas.

Esse tipo de banco de dados é adequado para sistemas de controle de estoque, pois garante **integridade dos dados, consistência nas transações e facilidade de consulta das informações**.

---

# 1. MER – Modelo Entidade-Relacionamento

O Modelo Entidade-Relacionamento representa as entidades principais do sistema e os relacionamentos entre elas.

## Entidades

### Categoria
Armazena as categorias das bebidas.

Atributos:

- id_categoria (PK)
- nome_categoria
- descricao

---

### Produto

Armazena as informações das bebidas cadastradas no sistema.

Atributos:

- id_produto (PK)
- nome
- marca
- volume
- preco
- quantidade_estoque
- id_categoria (FK)

---

### Movimentacao_Estoque

Registra todas as movimentações de entrada e saída de produtos no estoque.

Atributos:

- id_movimentacao (PK)
- id_produto (FK)
- tipo_movimentacao
- quantidade
- data_movimentacao
- observacao

---

## Relacionamentos

Categoria (1) —— (N) Produto

Um produto pertence a uma única categoria, mas uma categoria pode possuir vários produtos.

Produto (1) —— (N) Movimentacao_Estoque

Um produto pode possuir várias movimentações de estoque ao longo do tempo.

---

# 2. Projeto Físico da Base de Dados

O projeto físico define como as entidades serão implementadas no banco de dados por meio de tabelas.

---

## Tabela: categoria

| Campo | Tipo de Dado | Restrição |
|------|-------------|-----------|
| id_categoria | INT | PK, AUTO_INCREMENT |
| nome_categoria | VARCHAR(100) | NOT NULL |
| descricao | VARCHAR(255) | |

---

## Tabela: produto

| Campo | Tipo de Dado | Restrição |
|------|-------------|-----------|
| id_produto | INT | PK, AUTO_INCREMENT |
| nome | VARCHAR(150) | NOT NULL |
| marca | VARCHAR(100) | |
| volume | VARCHAR(50) | |
| preco | DECIMAL(10,2) | |
| quantidade_estoque | INT | DEFAULT 0 |
| id_categoria | INT | FK |

Chave estrangeira:

produto.id_categoria → categoria.id_categoria

---

## Tabela: movimentacao_estoque

| Campo | Tipo de Dado | Restrição |
|------|-------------|-----------|
| id_movimentacao | INT | PK, AUTO_INCREMENT |
| id_produto | INT | FK |
| tipo_movimentacao | VARCHAR(10) | NOT NULL |
| quantidade | INT | NOT NULL |
| data_movimentacao | DATETIME | NOT NULL |
| observacao | VARCHAR(255) | |

Chave estrangeira:

movimentacao_estoque.id_produto → produto.id_produto

---

# 3. Script SQL de Criação das Tabelas

```sql
CREATE TABLE categoria (
    id_categoria INT AUTO_INCREMENT PRIMARY KEY,
    nome_categoria VARCHAR(100) NOT NULL,
    descricao VARCHAR(255)
);

CREATE TABLE produto (
    id_produto INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    marca VARCHAR(100),
    volume VARCHAR(50),
    preco DECIMAL(10,2),
    quantidade_estoque INT DEFAULT 0,
    id_categoria INT,
    FOREIGN KEY (id_categoria) REFERENCES categoria(id_categoria)
);

CREATE TABLE movimentacao_estoque (
    id_movimentacao INT AUTO_INCREMENT PRIMARY KEY,
    id_produto INT,
    tipo_movimentacao VARCHAR(10) NOT NULL,
    quantidade INT NOT NULL,
    data_movimentacao DATETIME NOT NULL,
    observacao VARCHAR(255),
    FOREIGN KEY (id_produto) REFERENCES produto(id_produto)
);

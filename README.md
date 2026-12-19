<div align="center">
  <img src="public/logotipo.png" width="170" alt="Logotipo do Acervo Allegro">
  <h1>Acervo Allegro</h1>
  <p>Loja virtual de instrumentos musicais • Projeto acadêmico full stack</p>
  <img alt="Angular 22" src="https://img.shields.io/badge/Angular-22-B52E51?style=flat-square">
  <img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square">
  <img alt="Java 21" src="https://img.shields.io/badge/Java-21-995126?style=flat-square">
  <img alt="Spring Boot 4" src="https://img.shields.io/badge/Spring_Boot-4-397643?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square">
</div>

## Como funciona:
No **Acervo Allegro**, o cliente pode pesquisar instrumentos pelo nome, comparar ofertas e montar uma cesta. Depois de entrar na conta, ele pode ajustar as quantidades e finalizar uma compra simulada. A loja registra o pedido sem processar pagamentos.

## A vitrine:

A vitrine reúne os instrumentos com foto, preço original e valor promocional. Nesta compra de exemplo, o cliente escolhe um violão e uma guitarra.

![Vitrine com violão acústico, guitarra elétrica e teclado musical](docs/vitrine.png)

### Da escolha ao pedido:

<details>
<summary><strong>1. Detalhes do violão acústico</strong></summary>

A página mostra a descrição do instrumento e a redução de R$ 599,90 para R$ 549,90.

![Detalhes do violão acústico](docs/detalhe.png)

</details>

<details>
<summary><strong>2. Cadastro de cliente</strong></summary>

O formulário solicita nome, e-mail, senha com confirmação, CPF e telefone.

![Cadastro de cliente](docs/cadastro.png)

</details>

<details>
<summary><strong>3. Acesso à conta</strong></summary>

O cliente pode entrar com e-mail e senha, recuperar o acesso ou iniciar um cadastro.

![Acesso à conta](docs/login.png)

</details>

<details>
<summary><strong>4. Cesta de compras</strong></summary>

O violão de R$ 549,90 e a guitarra de R$ 1.199,90 somam **R$ 1.749,80**. Antes de finalizar, o cliente pode alterar as quantidades ou remover itens.

![Cesta de compras](docs/cesta.png)

</details>

<details>
<summary><strong>5. Confirmação do pedido</strong></summary>

A confirmação do pedido **#5** mostra a data da compra e o mesmo total de **R$ 1.749,80** calculado na cesta.

![Confirmação do pedido](docs/pedido.png)

</details>

## Por dentro da loja

| Tecnologia | Papel no projeto |
| --- | --- |
| Angular e Bootstrap | Organizam a vitrine, os formulários e a cesta em uma interface responsiva. |
| Java e Spring Boot | A API REST recebe as buscas, gerencia o acesso à conta e registra os pedidos. |
| Spring Data JPA e PostgreSQL | Armazenam os dados de clientes, produtos, pedidos e seus respectivos itens. |

##

<sub>Desenvolvido por <a href="https://github.com/ticiaalm">Letícia Almeida Silva</a> e Micael Pereira Kutner | Projeto desenvolvido na disciplina de Programação Web do curso de Análise e Desenvolvimento de Sistemas da FATEC Ipiranga.</sub>
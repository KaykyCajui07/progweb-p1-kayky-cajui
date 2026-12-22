# Relatório de Avaliação Heurística — Projeto 1

- Autor(a): Kayky Cajui
- Projeto: Sistema de controle de locadora de veículos (clientes, veículos e locações), com API em Node, Express e SQLite e frontend em JavaScript puro
- O que foi avaliado: frontend publicado (https://p1-kaykycajui.vercel.app) e frontend local (http://localhost:5500)
- Navegador: Microsoft Edge (InPrivate), edge://159.0.4402.55>

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: 100 / 100 ![Lighthouse antes](docs/s6/lighthouse-antes.png)
- Depois das correções: 100 / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Teste do teclado

- Consegui cadastrar um item só com o teclado? Sim: o Tab alcança todos os campos e botões, e o Enter dentro de um campo envia o formulário.
- O foco é visível? Sim.
- Depois de remover um item, o foco foi para: < nenhum elemento visível; precisei apertar Tab mais de uma vez para voltar à tabela>

## Problema 1
- Onde: Faixa de avisos (topo da página), usada pelas três seções
- O que observei: Ao clicar em "Registrar locação" sem escolher o cliente, a faixa vermelha "Selecione o cliente." aparece no topo da página, acima da seção Clientes e bem longe do formulário de Locações. Dependendo do tamanho da janela, ela fica fora da área visível e preciso rolar para cima para saber o que aconteceu. O mesmo vale para os avisos de sucesso e de erro de Veículos.
- Heurística violada: 1 · Visibilidade do status do sistema (específico de SPA: erro e sucesso sem recarregar a página)
- Gravidade: 3
- Correção proposta: Mostrar o aviso junto ao formulário da seção em que a ação foi feita, ou rolar a tela até o aviso depois de cada ação.
- Evidência: ![Aviso no topo, longe do formulário de Locações](docs/s6/p1.png)

## Problema 2
- Onde: Formulários de Cliente, Veículo e Locação
- O que observei: Se envio o formulário de cliente em branco, aparece só "Informe o nome." na faixa vermelha do topo. Nenhum campo é destacado, a faixa cita um erro de cada vez (o CPF só é cobrado depois de preencher o nome) e nenhum campo obrigatório é marcado: só o E-mail diz "(opcional)".
- Heurística violada: 9 · Reconhecer, diagnosticar e sair do erro (WCAG: U · Compreensível, identificação de erros)
- Gravidade: 3
- Correção proposta: Marcar cada campo com erro (`is-invalid`, `aria-invalid`) e escrever a mensagem logo abaixo dele, ligada por `aria-describedby`, mostrando todos os erros de uma vez. Indicar com um asterisco os campos obrigatórios.
- Evidência: ![Formulário de cliente enviado em branco](docs/s6/p2.png)

## Problema 3
- Onde: Janelas de confirmação de "Remover" e "Devolver"
- O que observei: A pergunta diz "Remover o cliente #3?" ou "Registrar a devolução da locação #4?". Para ter certeza, preciso lembrar quem é o #3 ou olhar a tabela de novo.
- Heurística violada: 6 · Reconhecer em vez de lembrar
- Gravidade: 3
- Correção proposta: Mostrar o nome na pergunta: `Remover o cliente "Ana Silva"?`, `Remover o veículo ABC1D23?`, `Registrar a devolução do veículo ABC1D23, alugado por Ana Silva?`.
- Evidência: ![Confirmação com número no lugar do nome](docs/s6/p3.png)

## Problema 4
- Onde: Coluna "Ações" das três tabelas
- O que observei: No painel de acessibilidade do DevTools (e para um leitor de tela), todos os botões da coluna têm o mesmo nome: "Editar", "Remover" ou "Devolver", sem dizer de qual cliente, veículo ou locação.
- Heurística violada: WCAG R · Robusto (nome acessível do botão sem contexto)
- Gravidade: 2
- Correção proposta: Dar a cada botão um nome completo com `aria-label`, como "Editar cliente Ana Silva" ou "Remover veículo ABC1D23".
- Evidência: (opcional)

## Problema 5
- Onde: Tabelas de Clientes, Veículos e Locações
- O que observei: Nenhuma lista tem busca ou filtro. Na tabela de Locações, as devolvidas ficam misturadas com as ativas, e com muitos registros preciso rolar a lista inteira.
- Heurística violada: 7 · Flexibilidade e eficiência de uso
- Gravidade: 2
- Correção proposta: Campo de busca por nome ou placa e filtro "Somente ativas" em Locações.
- Evidência: (opcional)

## Problema 6
- Onde: Cabeçalho da página e tabelas
- O que observei: O cabeçalho exibe "SPA em Vanilla JS consumindo a API da Locadora", texto que só interessa a quem desenvolve. As tabelas também mostram a coluna "#" com o id interno de cada registro.
- Heurística violada: 8 · Design estético e minimalista
- Gravidade: 1
- Correção proposta: Trocar o subtítulo por uma frase para o usuário ("Cadastro de clientes, veículos e locações") e remover a coluna "#".
- Evidência: ![Cabeçalho com subtítulo técnico e coluna #](docs/s6/lighthouse-antes.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| 3 | As janelas de confirmação de remover e devolver passaram a mostrar o nome do cliente ou a placa do veículo (`frontend/js/main.js`) | <hash curto> |
| 4 | Cada botão das tabelas ganhou um nome completo com `aria-label`, como "Editar cliente Ana Silva" (`frontend/js/ui/*View.js`) | <hash curto> |

## Resumo

- Total de problemas: 6
- De gravidade 3 ou 4: 3 (problemas 1, 2 e 3)
- De acessibilidade: 2 (problemas 2 e 4) · Específicos de SPA: 1 (problema 1)
- Os 3 que vou resolver no Projeto 2 (protótipo da próxima semana):
  1. Problema 2: mostrar os erros junto de cada campo, todos de uma vez, porque hoje a pessoa corrige um erro por tentativa sem saber onde está.
  2. Problema 1: levar o aviso de sucesso e de erro para perto do formulário, porque hoje a pessoa não vê o resultado da ação.
  3. Problema 5: incluir busca e filtro nas listas, porque com muitos registros hoje é preciso rolar a tabela inteira.
# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Kayky Cajui

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Botão de salvar | Está escrito "POST" | 2 (mundo real) | 3 |
| 2 | Campos do formulário | Os campos mostram "nm_cliente", "nr_doc" e "ds_email" em vez de Nome, CPF e E-mail | 2 (mundo real) | 3 |
| 3 | Campos do formulário | Não há rótulo fixo acima dos campos; ao começar a digitar, o texto que dizia o que preencher desaparece | 6 (reconhecimento em vez de memorização) | 3 |
| 4 | Campo CPF | Não mostra o formato esperado nem se é obrigatório; ao digitar 111.222.333-44, o cadastro falha | 5 (prevenção de erros) | 3 |
| 5 | Borda do campo CPF | Fica vermelha em qualquer falha, mesmo quando o problema é o nome ou o e-mail; só volta ao normal depois de um cadastro com sucesso | 9 (diagnosticar e recuperar erros) | 3 |
| 6 | Abrir a página, salvar e remover | A tabela fica vazia por cerca de 1 segundo e nada indica que está carregando; ao clicar em POST, nada muda até a resposta chegar | 1 (visibilidade do status) | 3 |
| 7 | Link "alt" | Ao clicar, os dados sobem para os campos, mas nada indica que estou editando: o botão continua "POST" e o título continua "Registro" | 1 (visibilidade do status) | 3 |
| 8 | Edição em andamento | Não existe botão para cancelar; para sair da edição preciso apagar os campos manualmente | 3 (controle e liberdade) | 2 |
| 9 | Botão ✕ | O cliente some da lista na hora, sem pedir confirmação e sem opção de desfazer; o ✕ é pequeno e fica colado no "alt" | 5 (prevenção de erros) | 4 |
| 10 | Cores dos botões | O botão de salvar é vermelho e o ✕ de excluir é verde, o contrário do esperado | 4 (consistência e padrões) | 3 |
| 11 | Cabeçalhos e títulos | "SISBANK :: MÓDULO CAD_CLI v0.3", "Registros (GET /clientes)" e as colunas "nm" e "doc" usam siglas e termos técnicos | 2 (mundo real) | 2 |
| 12 | Textos em geral | Títulos, linhas da tabela, nome do módulo e textos de exemplo estão em cinza muito claro sobre fundo branco e custam a ler | 8 (estética e design minimalista) | 3 |
| 13 | Foco do teclado | Ao navegar com Tab, nenhum elemento mostra contorno ou destaque; não sei onde estou | 1 (visibilidade do status) | 3 |


## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 92
- Depois do Passo A7: 99
- Depois do Passo A8: 100

## Teste do teclado

- Antes: consegui cadastrar um cliente só com o teclado? Não: o Tab não chega no botão POST.
- Depois: O tab consegue chegar ao Botão "Salvar Cliente", "Editar", "Remover"
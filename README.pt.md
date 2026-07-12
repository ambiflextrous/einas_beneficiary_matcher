# e-INAS Beneficiary Matcher

[English](./README.md) | **[Português](./README.pt.md)**

Um bookmarklet de navegador que acelera a alocação de beneficiários a um posto de pagamento no sistema **e-INAS / SISTAFE** de Moçambique, ao comparar uma lista de IDs de beneficiários do Excel com a lista apresentada no e-INAS e marcar automaticamente as caixas de seleção correspondentes.

Sem instalação, sem privilégios de administrador, sem extensão de navegador — é um simples marcador (bookmark) que corre um script dentro da própria página.

> **Versão atual: v6.3**

---

## O problema

O e-INAS apresenta os beneficiários de um distrito alguns de cada vez, sem forma de pesquisar por nome ou ID, e sem forma de ordenar a lista. Alocar os beneficiários de um posto significa percorrer a lista manualmente, página a página, à procura de nomes que constam de uma folha de Excel separada. Num distrito com dezenas de páginas, isto demora muito tempo e é fácil de errar.

## O que esta ferramenta faz

1. Copia a coluna **ID** da sua folha de Excel para um determinado posto.
2. Cola-a num pequeno painel que aparece sobre a página do e-INAS.
3. Clica em **Iniciar Automático**.
4. A ferramenta percorre o e-INAS sozinha, marcando a caixa de cada beneficiário que corresponde à sua lista, e para quando termina.

---

## Instalação

1. Abra o ficheiro [`einas_beneficiary_matcher.html`](./einas_beneficiary_matcher.html) no Firefox.
2. Certifique-se de que a barra de marcadores está visível (`Ctrl+Shift+B`).
3. Arraste o botão azul **"Verificador de Beneficiários"** para a barra de marcadores.

É só isto — nada é instalado no computador, e não são necessários privilégios de administrador. Se arrastar não funcionar, clique com o botão direito na barra de marcadores → *Novo Marcador*, e cole o código apresentado na página.

## Como usar

1. Na página de listagem de beneficiários do e-INAS, filtre pelo distrito/bairro correto usando os **Filtros de Pesquisa** do próprio e-INAS, e clique em **Aplicar Filtros** como habitualmente.
2. No Excel, selecione a coluna `NUMERO IDENTIFICACAO` para esse posto (uma coluna — não é preciso o nome, já que a correspondência é feita só pelo ID), e copie-a (`Ctrl+C`).
3. Clique no marcador. Aparece um painel no canto superior direito da página.
4. Cole (`Ctrl+V`) na caixa de texto e clique em **Carrega Códigos AF**.
5. Escolha um modo (ver abaixo).
6. Clique em **▶ Iniciar Automático**.

O painel mostra um registo (log) contínuo de cada beneficiário encontrado, e uma linha de estado com o progresso. Clique em **Limpar Código AF** antes de carregar uma nova lista para um posto diferente.

### Modos

| Modo | Caixa de seleção | Seleciona |
|---|---|---|
| Normal (predefinição) | desmarcada | Beneficiários que **estão** na lista colada |
| Modo Inverso | marcada | Beneficiários que **NÃO estão** na lista colada — útil para encontrar pessoas num posto que precisam de ser realocadas |

Marcar/desmarcar esta caixa só altera o que a *próxima* execução automática vai fazer — não verifica nem seleciona nada por si só. **A única ação que alguma vez marca uma caixa no e-INAS é clicar em "Iniciar Automático".** Carregar uma lista, limpá-la, e mudar de modo são todas ações inertes.

---

## Como funciona

O e-INAS é construído sobre o [ZK Framework](https://www.zkoss.org/), uma biblioteca Java de interfaces AJAX. A tabela de beneficiários e os seus controlos de paginação são widgets `Listbox` e `Paging` do ZK, o que influenciou vários detalhes de implementação:

- **A correspondência** é uma comparação exata de texto sobre o ID do beneficiário (sem espaços, em maiúsculas), lida do primeiro `<td>` de cada linha e comparada com a lista colada. Os IDs são únicos, pelo que não há ambiguidade na correspondência. Só se colam IDs — os nomes nunca fizeram parte da lógica de correspondência, pelo que a partir da v6.3 a segunda coluna deixou de ser necessária. O registo (log) continua a mostrar o nome real de cada correspondência, lido diretamente da linha do e-INAS.
- **A leitura das linhas está limitada a uma única tabela.** A página pode conter vários widgets de lista do ZK com as mesmas classes CSS (em testes, foram encontrados três, apenas um preenchido). O script fixa-se especificamente no `<tbody>` que contém as caixas de seleção reais, para nunca poder agir sobre uma lista não relacionada, mesmo que esta contenha por coincidência um ID correspondente.
- **Os cliques nas caixas de seleção** são feitos através de `.click()` no elemento `<span>` da caixa gerado pelo ZK, o que despoleta o próprio tratamento de eventos do ZK no lado do cliente e o pedido AJAX ao servidor correspondente — tal como um clique real de um utilizador.
- **A paginação** é automatizada clicando no botão "seguinte" e aguardando que o conteúdo das linhas mude genuinamente antes de verificar a página seguinte, em vez de usar um atraso fixo.
- **A deteção da última página** usa duas camadas: primeiro, o próprio contador de páginas do e-INAS (`página atual / total de páginas`, lido do widget de paginação), para uma paragem imediata e certa; se este não estiver disponível, recorre a notar que o conteúdo das linhas deixou de mudar após uma espera generosa e adaptativa.
- **Tempo de espera adaptativo**: o limite de espera para uma página carregar começa nos 20s e ajusta-se com base na mediana dos carregamentos recentes bem-sucedidos (mínimo 15s, máximo 45s), para que um carregamento ocasionalmente lento não seja confundido com "não há mais páginas".
- **O estado** (a lista carregada e o progresso encontrado) é guardado em `sessionStorage`, pelo que sobrevive a uma recarga da página dentro do mesmo separador do navegador.

## Propriedades de segurança

- Nunca desmarca uma caixa já marcada, em nenhum dos dois modos — só adiciona seleções.
- Nunca clica em nada sem um clique explícito em **Iniciar Automático**.
- Limite de segurança incorporado de 500 páginas no modo automático.
- Corre inteiramente no lado do cliente; nada é enviado para nenhum servidor além do próprio e-INAS.

## Limitações conhecidas

- Construído para uma implementação específica do e-INAS baseada em ZK; os nomes de classes CSS de que depende (`z-listitem`, `z-paging-next`, etc.) são específicos deste sistema e desta versão.
- O `sessionStorage` é por separador do navegador e é apagado quando o separador fecha — não é um registo permanente.
- Sem conjunto de testes automatizados; as alterações foram verificadas manualmente contra uma cópia capturada da página real.

## Histórico de versões

| Versão | Alteração |
|---|---|
| v1 | Bookmarklet inicial: colar lista, pré-visualização (dry-run), verificação manual, seleção real |
| v2 | Adicionada paginação automática (`Iniciar Automático`) |
| v3 | Correspondência de linhas limitada a uma única tabela (correção de segurança) |
| v4 | Tempo de espera adaptativo para carregamento de página, substituindo uma espera fixa de 8s |
| v5 | Adicionada verificação do contador de páginas do e-INAS, para deteção rápida e certa da última página |
| v6 | Removidos o modo de teste e o visualizador de pendentes; adicionado o Modo Inverso |
| v6.1 | Removido o botão de verificação manual; verificação automática ao carregar/mudar de modo |
| v6.2 | Revertida a verificação automática da v6.1 — configurar a ferramenta é agora totalmente inerte; só "Iniciar Automático" despoleta a seleção. Renomeado para Modo Inverso. |
| v6.3 | A lista colada passa a ser só IDs (uma coluna) — os nomes nunca foram usados na correspondência, pelo que a segunda coluna foi removida. |

## Aviso

Esta é uma ferramenta não oficial, construída para uso pessoal no fluxo de trabalho com o sistema e-INAS/SISTAFE de Moçambique. Não tem qualquer afiliação com o INAS nem com o Ministério do Trabalho, Género, e Acção Social. Verifique sempre os resultados antes de os usar para alocação de pagamentos.

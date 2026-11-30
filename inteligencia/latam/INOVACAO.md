# Inovação: tornar os julgamentos auditáveis

[English](INNOVATION.en.md) · [Guia LATAM](README.md)

**Proposta de produto · 29/11/2026 · Nenhuma funcionalidade abaixo é apresentada como implantada.**

O próximo salto do APT4ALL é mostrar quais evidências sustentam uma conclusão, onde ela é frágil e qual coleta pode mudar uma decisão. Este roteiro complementa o catálogo e o cálculo existente de similaridade entre perfis; similaridade não equivale a probabilidade de identidade ou autoria.

## Seis capacidades propostas

| ID | Capacidade | Decisão apoiada | Critério de aceitação |
|---|---|---|---|
| INO-01 | Mapa de lacunas | Onde pesquisar e onde falta visibilidade? | Cada recorte de país mostra evidências, período, cobertura e desconhecidos; ausência de relatos nunca recebe rótulo de segurança |
| INO-02 | Grafo de dependências da evidência | Que conclusões dependem de uma única observação? | Uma fonte pode ser desativada; o sistema mostra afirmações afetadas e relatos derivados; republicações compartilham a origem |
| INO-03 | Próxima coleta discriminante | Qual informação separa hipóteses concorrentes? | Cada tarefa declara hipóteses diferenciadas, resultado esperado, impacto na decisão, custo e viabilidade; revisão humana e justificativa são obrigatórias |
| INO-04 | Dependências do negócio | Que caminho permite impacto e onde falta controle? | Comportamento documentado é ligado a dependência, possível impacto e telemetria ausente; cenário hipotético permanece marcado; integração TCE exige contrato e testes próprios |
| INO-05 | Histórico de julgamentos | O que era razoável concluir em determinada data? | Versões preservam julgamento anterior, novas evidências, motivo e consequências; a data de publicação não substitui a do evento |
| INO-06 | Teste sua atribuição | A conclusão sobrevive à perda de sua principal fonte? | Um caso, três hipóteses e dependências explícitas; simulação removível, exportação da nota e retorno ao estado original; nenhuma atribuição automática |

## Primeiro incremento: INO-06

Usar **LATAM-012, Grandoreiro**, como piloto documental: ele permite distinguir continuidade de família, distribuidores e operadores após intervenção. As fontes e ressalvas estão no [capítulo 18](CADERNO.md#m18); a seleção final de proposições precisa de revisão editorial antes de virar dataset do protótipo.

As hipóteses de trabalho são: H1, continuidade da mesma unidade operacional; H2, distribuidores independentes utilizando a família; H3, sucessão ou transferência parcial de capacidades. Não se pressupõe que sejam exaustivas ou mutuamente exclusivas em todos os períodos. O recorte temporal deve ser definido antes da comparação.

Fluxo previsto:

1. Abrir o caso e ler pergunta, janela, destinatário e três hipóteses.
2. Inspecionar cada proposição, fonte, localizador e relação de dependência.
3. Desativar uma observação original; os relatos derivados deixam de contar como suporte independente na simulação.
4. Mostrar quais fundamentos foram retirados, quais permanecem e quais alternativas não foram distinguidas. “Sem suporte nesta seleção” não significa “falso”.
5. Sugerir coleta pública que discrimine as alternativas, com explicação do resultado que faria o analista revisar o julgamento.
6. Exportar uma nota com julgamento humano, fontes ativas, exclusões da simulação, limites e data; restaurar a visualização sem modificar o registro original.

## Contrato mínimo de dados proposto

| Entidade | Campos essenciais | Restrição |
|---|---|---|
| Caso | ID, pergunta, destinatário, janela, decisão | Não criar relação de alias apenas pelo nome |
| Fonte | ID, URL, publicador, publicação, revisão, acesso | Data desconhecida é nula, nunca a data de execução |
| Observação | ID, fonte, localizador, período, origem, derivações | Ciclos de dependência e referências inexistentes são erros |
| Proposição | ID, texto, escopo, observações, ressalvas | Separar observação de interpretação e atribuição do fornecedor |
| Hipótese | ID, caso, enunciado, alternativas | Registrar evidência favorável, contrária e não discriminante |
| Julgamento | ID, versão, autor/revisor, data, justificativa, substitui | Não sobrescrever versão histórica; evitar dados pessoais desnecessários |
| Coleta | ID, pergunta discriminante, fontes permitidas, custo, resultado decisivo | Sem contato com atores, credenciais ou testes em sistemas de terceiros |

Esse contrato é uma especificação, não um schema já aceito pelo Atlas ou pelo TCE. Campos de país precisam de papel semântico: alvo, operação atribuída, idioma, infraestrutura ou jurisdição. Evidências compartilhadas devem manter o mesmo ID de origem.

## Critérios de teste do protótipo

- Dois artigos que derivam da mesma pesquisa contam como uma origem; remover a origem afeta os dois.
- Uma evidência independente permanece visível após a retirada de outra, sem aumento artificial da confiança.
- Uma fonte contraditória continua representada e não é descartada para melhorar a aparência da conclusão.
- Datas desconhecidas, IDs ausentes e ciclos produzem mensagens claras; entrada inválida não gera uma nota aparentemente válida.
- Texto fornecido pelo usuário é exibido como texto; links aceitam protocolos seguros. O protótipo não busca URLs arbitrárias automaticamente.
- Navegação por teclado, leitura em celular e exportação legível são verificadas antes de publicação.
- Um caso sintético acompanha o caso real para testar o mecanismo sem transformar dados de exercício em inteligência factual.

## Sequência de implementação

| Etapa | Entrega | Dependência e condição de saída |
|---|---|---|
| 1 · Curadoria | Proposições do piloto e bibliografia normalizada | Revisão da fonte primária e da independência; nenhum alias promovido automaticamente |
| 2 · Dados | Schema versionado, validador e caso sintético | Datas, tipos, referências e ciclos testados; só biblioteca padrão no backend Python |
| 3 · Protótipo | Leitura estática e simulação de remoção | Todos os critérios funcionais acima passam; avaliação humana da nota |
| 4 · Integração | Entrada no site e ligação editorial ao Atlas | PT/EN, acessibilidade, links e isolamento da base gerada verificados |
| 5 · Expansão | INO-01 a INO-05 por necessidade comprovada | Cada capacidade tem caso de uso e medida de utilidade, antes de aumentar a carteira |

## Medir utilidade

Medir a proporção de julgamentos com evidência rastreável, dependências descobertas, hipóteses efetivamente diferenciadas, tempo para corrigir uma conclusão e decisões defensivas alteradas. Volume de nomes, links e mapas não substitui essas medidas.

Não inventar percentuais de confiança nem converter a pontuação de similaridade do Atlas em probabilidade de autoria. O sistema organiza razões para um julgamento revisável; a responsabilidade analítica permanece humana.

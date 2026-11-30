# APT4ALL — Caderno mestre de inteligência Brasil–LATAM

**Pesquisa documental · edição 4.0 · 29 de novembro de 2026 · TLP:CLEAR**

**Finalidade:** reunir a pesquisa e as decisões desta pesquisa em uma referência operacional para investigação de ameaças cibernéticas com origem, infraestrutura ou alvos na América Latina. Este documento amplia o dossiê anterior, integra a carteira de casos e estabelece uma estrutura de produção de inteligência. Não é um inventário exaustivo, uma atribuição judicial ou um serviço de monitoramento já implantado.

**Como ler:** a Parte I é a orientação consolidada e atualizada. A Parte II preserva as fichas e referências do dossiê de 10/11. A Parte III preserva a carteira de 12/11, com correções e atualizações explicitadas na Parte I. Datas internas dos anexos são históricas; a data desta capa não renova todas as evidências. S01–S47 identificam fontes da Parte II; R1–R6, fontes da Parte III; N01–N18, fontes das ampliações. Os capítulos 17–24 trazem a expansão de 29/11/2026 e prevalecem sobre pendências anteriores que tenham sido explicitamente revisadas.

> **Nota de integração ao repositório — 29/11/2026:** este caderno preserva a pesquisa e suas revisões históricas. Menções a “não publicado no GitHub” descrevem o momento de elaboração dos capítulos, anterior a esta integração. A edição não revalida todas as fontes nem transforma propostas em funcionalidades. Consulte o [guia editorial](README.md) e o [plano de inovação](INOVACAO.md) para o estado desta entrega. O texto integral está em português; o [guia em inglês](README.en.md) oferece o resumo e a carteira, sem se apresentar como tradução integral.

## Índice principal

1. [O que foi decidido e produzido](#m01)
2. [Avaliação executiva e mudanças de julgamento](#m02)
3. [Taxonomia e mapa de entidades](#m03)
4. [Novas evidências e correções](#m04)
5. [Cobertura geográfica e lacunas](#m05)
6. [Carteira base: 16 casos, ampliada para 19 no capítulo 19](#m06)
7. [Fichas dos novos eixos](#m07)
8. [Plano de fontes e coleta](#m08)
9. [Modelo de dados e grafo de evidências](#m09)
10. [Método analítico e controle de qualidade](#m10)
11. [Do contexto à decisão defensiva](#m11)
12. [Catálogo de produtos de inteligência](#m12)
13. [Arquitetura proposta para APT4ALL](#m13)
14. [Operação, cronograma e prioridades](#m14)
15. [Exercícios e modelos preenchíveis](#m15)
16. [Bibliografia nova, cobertura e limitações](#m16)
17. [Expansão regional 4.0](#m17)
18. [Grandoreiro: continuidade após 2024](#m18)
19. [Novos casos: Careto, Zanubis e iServer](#m19)
20. [Seis recortes geográficos](#m20)
21. [Avaliar o efeito de intervenções](#m21)
22. [Evidências negativas e circularidade](#m22)
23. [Entregas e critérios de aceitação](#m23)
24. [Fontes e balanço de revisão](#m24)
25. [Parte II — Dossiê histórico integral](#anexo-dossie)
26. [Parte III — Carteira inicial integral](#anexo-carteira)

# Parte I — Consolidação, ampliação e direção operacional

<a id="m01"></a>
## 1. O que foi decidido e produzido

O trabalho começou com a pergunta “quais atores do APT4ALL são brasileiros?”. A pesquisa mostrou que esse filtro mistura localização, idioma, vitimologia e atribuição. A decisão seguinte foi ampliar para Brasil–LATAM e, depois, organizar investigações orientadas a perguntas. O escopo vigente é **ameaças contra LATAM, com uma camada específica para conexões brasileiras**.

| Etapa | Entrega já produzida | Uso correto | O que não foi feito |
|---|---|---|---|
| Auditoria APT4ALL | Snapshot do commit indicado na Parte II; revisão dos 11 registros BR | Diagnóstico daquele catálogo e momento | Recontagem do repositório em novembro de 2026 |
| Dossiê Brasil | Fichas, aliases, famílias, cronologia e bibliografia | Base documental com níveis de atribuição | Identificação civil inédita ou validação de C2 ativo |
| Ampliação LATAM | Espionagem regional, exposição, economia criminal e método | Contextualização e perguntas investigativas | Cobertura equivalente de todos os países |
| Carteira inicial | LATAM-001 a LATAM-004 | Gestão de casos e hipóteses | Investigações encerradas sobre todos os operadores |
| Presente consolidação | Atualizações, 12 casos adicionais e estrutura operacional | Referência principal para continuar | Publicação no GitHub, automação ou implantação de plataforma |

As quatro distinções que permanecem obrigatórias são: **ator versus ferramenta; origem versus alvo; observação versus hipótese; publicação versus evento**. A ampliação muda a abrangência, não relaxa esses critérios.

A carteira original continua útil como documento independente, mas as prioridades e correções desta Parte I são a referência mais recente. O leitor não precisa comparar versões para descobrir as mudanças: elas estão no capítulo 4.

<a id="m02"></a>
## 2. Avaliação executiva e mudanças de julgamento

**Julgamento 1 — A carteira precisa de dois centros de gravidade: perda financeira e coleta de informação.** Esse é um julgamento de organização do trabalho. Os casos reunidos incluem fraude bancária, acesso comercializável, extorsão e espionagem; os impactos, consumidores e evidências necessários variam. Um relatório único de “principais hackers” não resolve essas diferenças.

**Julgamento 2 — Parte da atribuição deve permanecer no nível de campanha.** Não existe obrigação analítica de encontrar um nome de grupo para toda ocorrência. Um conjunto delimitado por procedimento, período e infraestrutura pode sustentar uma decisão defensiva mesmo quando sua autoria permanece desconhecida. Uma família utilizada por múltiplos operadores deve ter uma ficha técnica própria e relações separadas com os usuários conhecidos.

**Julgamento 3 — Extorsão e mobile precisam deixar de ser apenas temas adjacentes.** A nova pesquisa inclui casos regionais com abuso de recursos administrativos e fraude NFC. Eles ampliam os mecanismos de impacto cobertos. Não há base para concluir que esses mecanismos superaram outros em toda a região; sua inclusão se justifica por evidência documentada e utilidade defensiva. [N03–N04]

**Julgamento 4 — A força de uma fonte depende da pergunta.** Um comunicado de vítima pode ser forte para indisponibilidade e insuficiente para autoria. Um relatório técnico pode sustentar a identificação do malware e não o mandante. Um diretório pode localizar um CSIRT sem demonstrar sua capacidade operacional. Avaliar cada proposição, não atribuir confiança uniforme à página inteira.

**Julgamento 5 — A expansão deve reduzir lacunas de decisão.** Acrescentar cem nomes sem fontes não melhora a carteira. A estrutura abaixo amplia casos, setores, evidências e produtos. Sucesso significa distinguir melhor relações e apoiar decisões, inclusive decidir não atribuir.

<a id="m03"></a>
## 3. Taxonomia e mapa de entidades

### 3.1 Tipos que precisam existir na base

| Tipo | O que representa | Relação permitida | Erro recorrente |
|---|---|---|---|
| Ator ou conjunto de intrusões | Unidade analítica definida por uma fonte | Conduz campanha; utiliza ferramenta | Confundir rótulo comercial com organização formal |
| Persona | Identidade pública ou pseudônimo observado | Reivindica; anuncia; administra quando demonstrado | Equiparar conta e pessoa sem prova |
| Campanha | Atividade delimitada por objetivo, tempo e evidência | Atinge setor; utiliza recurso | Mesclar campanhas apenas pelo idioma |
| Família/variante | Conjunto técnico de software | Deriva de; é distribuída por | Contar cada versão como novo ator |
| Serviço criminal | Função oferecida a terceiros | Fornece a; comercializa | Atribuir todos os clientes ao fornecedor |
| Infraestrutura | Recurso técnico com intervalo temporal | Hospeda; resolve para; recebe conexão | Usar geolocalização como nacionalidade |
| Organização/serviço | Vítima, alvo ou intermediário legítimo | Foi alvo de; sofreu impacto confirmado | Confundir marca imitada com vítima comprometida |
| Evidência/fonte | Base para uma afirmação | Sustenta; contradiz; cita | Somar republicações como confirmação independente |
| Evento/impacto | Ocorrência e consequência | Interrompe; expõe; modifica | Tratar alerta como perda financeira confirmada |

### 3.2 Mapa consolidado de rótulos

A tabela orienta a navegação nas fichas anteriores. **Não revalida nesta data todas as atribuições**. Relações sem equivalência demonstrada permanecem separadas.

| Conjunto de nomes | Categoria de trabalho | Decisão de organização | Onde aprofundar |
|---|---|---|---|
| PLUMP SPIDER; BREEZE COMET; UNC5669 | Intrusões financeiras e sobreposições publicadas | Preservar escopo de cada fornecedor | Parte II, 3.1; LATAM-009 |
| Exilware; BraZetsu | Persona/ator e framework | Duas entidades ligadas, não aliases | Parte II, 3.2; LATAM-007 |
| SAMBA SPIDER; Malteiro; UNC5176 | Rótulos ligados à distribuição bancária | Revisar equivalências por campanha | Parte II, 3.3–3.4; LATAM-008 |
| Mispadu; URSA | Família e nomenclatura técnica | Separar de seus distribuidores | Parte II, 3.3–3.4 |
| TA558; ODYSSEY SPIDER; RevengeHotels | Equivalências atribuídas a fornecedores | Não mesclar históricos sem delimitação | Parte II, 3.5; LATAM-002 |
| ROBOT SPIDER; CryptersAndTools; Fsociety | Prestador de proteção de binários | Analisar serviço e clientes separadamente | Parte II, 3.6 |
| Prilex | Nome usado para ator e malware | Criar entidades com tipos explícitos | Parte II, 3.7; LATAM-013 |
| Grandoreiro | Família e operações associadas | Separar operação interrompida de campanhas posteriores | Parte II, 3.8; LATAM-012 |
| TeamXRat; theMx0nday; Poseidon | Casos históricos heterogêneos | Preservar datas e lacunas de continuidade | Parte II, 3.9–4.1 |
| SLIM SPIDER | Perfil com informação pública limitada | Não completar lacunas por analogia | Parte II, 3.11 |
| PINEAPPLE; Astaroth/Guildma | Distribuição e família | Relação de uso, não igualdade entre tipos | Parte II, 4.2 |
| Water Saci; SHADOW-WATER-063 | Registros com níveis distintos de validação | Revisar fontes antes de associação | Parte II, 2 e 4 |
| TA2725 | Cluster com alias disputado no catálogo | Manter separado de PLUMP | Parte II, 2.2 e 4 |
| SambaSpy; Sorillus; Coyote; PixPirate; BRATA; Ghimob | Famílias e linhas de campanha | Não chamar todas de organizações brasileiras | Parte II, 4; LATAM-014 |
| LAPSUS$; USDoD; N4ughtysecTU | Grupo transnacional, persona e alegações | Fichas distintas, com condição da evidência | Parte II, 5 |
| Demonsad; Newsec Group; Pryzraky Group; Sprek3rsSec | Rótulos com corroboradores insuficientes | Fila de validação; não inflar contagem | Parte II, 2.1 |
| BlindEagle/APT-C-36 | Cluster regional | Atualização disponível, origem em aberto | LATAM-003; N02 |
| FamousSparrow; Earth Krahang; Machete | Espionagem: casos distintos | Não fundir por motivação ou região | Parte II, 14; LATAM-004/016 |
| JanelaRAT | Família com variantes regionais | Comparar variante, campanha e operador | LATAM-001 |
| NGate/HandyPay trojanizado | Família e aplicação legítima abusada | Não atribuir malícia ao produto original | LATAM-005; N03 |
| XEntry Team | Autodenominação em incidente descrito | Tratar como rótulo limitado ao caso | LATAM-006; N04 |
| Pegasus | Produto de vigilância e usos documentados | Separar fornecedor, operador e mandante | LATAM-010; N07 |

<a id="m04"></a>
## 4. Novas evidências e correções

### 4.1 FamousSparrow: pendência parcialmente resolvida

O PDF público ESET referente a abril–setembro de 2026 foi aberto e a seção pertinente examinada. Ela registra continuidade das operações de FamousSparrow na América do Sul. Isso resolve a pendência de consultar o material relevante ao caso, mas não equivale a revisar exaustivamente todos os grupos do relatório. Suas porcentagens globais de setores e técnicas não devem ser apresentadas como estatísticas específicas de LATAM. [N01]

**Mudança no caso LATAM-004:** evidência temporal ampliada até a janela abril–setembro de 2026; nenhuma afirmação de atividade confirmada em novembro. Atribuição e geopolítica continuam com graus de evidência separados.

### 4.2 BlindEagle: atualização além da base de 2024

Check Point publicou em 10/03/2025 análise de campanhas contra a Colômbia com arquivos .url, serviços legítimos usados na distribuição e Remcos. A fonte distingue uma técnica semelhante daquela associada à CVE-2024-43451 de exploração direta dessa vulnerabilidade. [N02]

**Mudança no caso LATAM-003:** já existe um corroborador técnico de outro fornecedor para atividade posterior à base de 2024. Isso não resolve a hipótese de origem brasileira. Não reproduzir “mais perigoso” do título como ranking demonstrado.

### 4.3 Mobile: nova ficha de fraude NFC

ESET descreve em 21/04/2026 uma variante de NGate que abusa de uma versão trojanizada de HandyPay, com campanha contra usuários Android no Brasil desde novembro de 2025. A distribuição envolve páginas falsas; a pesquisa trata o uso de IA como avaliação com prova definitiva ausente. [N03]

**Correção conceitual:** retransmissão de dados NFC, captura de PIN, controle remoto do dispositivo e fraude Pix são mecanismos distintos. Não reunir todos sob “clonagem” nem apresentar quebra universal da criptografia do cartão.

### 4.4 Extorsão com recursos legítimos

Kaspersky documenta incidentes de maio–junho de 2026 na Colômbia e no México, incluindo abuso de BitLocker e impressoras. Em um dos casos mexicanos aparece a autodenominação XEntry Team. A própria divulgação ressalva que semelhanças nas notas não estabelecem conclusivamente o mesmo ator nos incidentes. [N04]

**Mudança de cobertura:** abrir uma ficha de mecanismo e incidentes, sem criar uma identidade regional única a partir do texto de resgate.

### 4.5 Divergência numérica preservada

Recorded Future descreve 452 registros regionais em 2025 derivados de vítimas listadas em blogs de ransomware. A página informa 128 para o Brasil na comparação entre países e 130 em um parágrafo subsequente. A diferença não foi reconciliada pela fonte nesta coleta. [N05]

**Tratamento:** não calcular crescimento ou participação brasileira com um valor escolhido arbitrariamente. Registrar as duas passagens, a unidade de observação e a pendência. São registros baseados em publicações de extorsão; não representam todos os incidentes nem confirmação individual de cada alegação.

### 4.6 Linguagem quantitativa mais precisa

A página pública CrowdStrike sobre seu relatório regional descreve aumento de 15% em vítimas nomeadas em sites de extorsão/ransomware e quase 38% em anúncios de acesso entre 2023 e 2024. [N06] A formulação correta conserva essa base de coleta: “aumentaram os registros observados”, não “o cibercrime regional cresceu exatamente nessa proporção”.

O CERT.br também esclarece que parte de suas séries deriva de notificações voluntárias; mudanças no volume podem ter causas além da atividade maliciosa. [N08] A mesma cautela metodológica deve acompanhar qualquer painel nacional.

<a id="m05"></a>
## 5. Cobertura geográfica e lacunas

Esta é uma matriz de **cobertura do corpus**, não um mapa de intensidade da ameaça. “Lacuna” significa falta de profundidade nesta pesquisa. A mesma organização pode atuar em mais de um país, e países mencionados como alvos não indicam origem dos atacantes.

| Recorte | Evidência disponível no material | Questão que deve orientar a próxima coleta |
|---|---|---|
| Brasil | Fichas brasileiras; JanelaRAT; NGate; acesso e pagamentos | Como separar desenvolvimento, distribuição, operação e monetização? |
| México | JanelaRAT; extorsão; vigilância documentada | Quais eventos têm confirmação técnica e quais são alegações? |
| Colômbia | BlindEagle; extorsão com ferramentas legítimas | O vetor e a cadeia foram preservados quando o payload mudou? |
| Argentina | Campanha governamental na ficha FamousSparrow | Qual é o período e o setor exatos de cada observação? |
| Equador | FamousSparrow e Machete histórico | O que é continuidade atual e o que é referência de 2019? |
| Peru | Ficha regional de espionagem; telemetria histórica | Quais fontes locais independentes complementam fornecedores? |
| Chile | Casos regionais anteriores e escopo de ferramentas | Seleção de domínio/idioma representa alvo pretendido ou infecção? |
| Venezuela | Espionagem regional e Machete histórico | Há evidência nova ou apenas repetição de casos antigos? |
| Guatemala e Honduras | Campanhas governamentais descritas na Parte II | Como obter confirmação contextual sem presumir vítimas nominadas? |
| Panamá | Campanha governamental descrita na Parte II | Qual elo entre organização, informação buscada e interpretação estratégica? |
| Costa Rica | Caso institucional de impacto de 2022 | Quais lições de continuidade de serviços podem ser extraídas? |
| Bolívia, Paraguai e Uruguai | Cobertura insuficiente para fichas nacionais | Localizar avisos, incidentes e fontes originais por país |
| El Salvador, Nicarágua e demais países centro-americanos | Cobertura desigual; referências históricas pontuais | Construir cronologia com evidência local e limites explícitos |
| República Dominicana, Cuba, Haiti e demais Caribe | Cobertura insuficiente ou telemetria agregada | Definir inclusão geográfica e evitar inferências por ausência |
| Porto Rico | Incluído na vitimologia da fonte ESET | Preservar como território na taxonomia, sem tratá-lo como Estado soberano |
| Guiana, Suriname e Caribe não hispanófono | Fora do núcleo linguístico inicial; relevante ao escopo LAC | Abrir trilha em inglês, francês e neerlandês quando a cobertura exigir |

**Modelo de ficha nacional:** período; escopo geográfico; fontes locais examinadas; campanhas confirmadas; setores; dependências transfronteiriças; unidades quantitativas; lacunas; perguntas; próxima revisão. Não preencher campos com generalizações culturais, desenvolvimento econômico presumido ou estereótipos sobre capacidade técnica.

Um país sem notícia recente não deve aparecer em verde como “baixo risco”. Um país com mais dados pode ter maior transparência ou cobertura comercial. A interface deve mostrar **estado da evidência** separadamente da **avaliação de exposição de uma organização**.

<a id="m06"></a>
## 6. Carteira ampliada: 16 casos

“Proposto” indica que a pergunta está definida e há base ou caminho documental; não significa investigação concluída. Prioridades abaixo são juízos de organização do trabalho. As fontes antigas mantêm suas datas originais.

| ID | Caso e pergunta decisiva | Base | Estado / prioridade |
|---|---|---|---|
| LATAM-001 | JanelaRAT: variantes nacionais equivalem a operadores distintos? | Parte III, R1 | Aberto / alta financeira |
| LATAM-002 | TA558: que elementos sustentam continuidade após troca de payload? | Parte III, R2/R5 | Aberto / alta operacional |
| LATAM-003 | BlindEagle: colaboração lusófona ou componente compartilhado? | S42 + N02 | Atualizado / média atribucional |
| LATAM-004 | FamousSparrow: qual exposição governamental é demonstrável? | S44 + N01 | Atualizado / alta governamental |
| LATAM-005 | NGate: qual mecanismo produz a fraude e onde há sinais defensivos? | N03 | Novo / alta mobile |
| LATAM-006 | Extorsão México–Colômbia: mesmo ator ou convergência de método? | N04 | Novo / alta resiliência |
| LATAM-007 | Exilware/BraZetsu: quais relações fornecedor–cliente são comprovadas? | S03 + N11 | Novo caso / alta ecossistema |
| LATAM-008 | SAMBA/Malteiro/UNC5176: alias, sobreposição ou clientes diferentes? | S04–S07 | Proposto / alta qualidade |
| LATAM-009 | PLUMP/BREEZE: qual fronteira entre acesso e operação financeira? | S01–S02 | Proposto / alta financeira |
| LATAM-010 | Vigilância comercial no México: o que a perícia atribui e a quem? | N07 | Novo histórico / média |
| LATAM-011 | Costa Rica 2022: quais dependências transformaram intrusão em crise de serviço? | N10 | Novo histórico / alta continuidade |
| LATAM-012 | Grandoreiro: o que mudou após a intervenção de 2024? | S14–S16 | Proposto / média longitudinal |
| LATAM-013 | Prilex: o que é operação, produto, afiliado ou imitação? | S12–S13 | Proposto / média pagamentos |
| LATAM-014 | Mobile regional: quais nomes descrevem família, variante ou operação? | S30–S33 + N03 | Proposto / média taxonomia |
| LATAM-015 | Hacktivismo: quais reivindicações têm efeito independentemente confirmado? | Parte II, 5 e 2.1 | Proposto / média qualidade |
| LATAM-016 | Machete/Poseidon: há continuidade demonstrável além dos relatórios históricos? | S20/S43 | Proposto / baixa até evidência nova |

**Ordem de execução sugerida:** resolver correções de alta propagação na base; aprofundar 001 e 004; depois 005 e 006; manter 003 e 008 em revisão atribucional. Casos históricos não devem consumir a maior parte da capacidade enquanto faltarem decisões atuais atendidas.

<a id="m07"></a>
## 7. Fichas dos novos eixos

### LATAM-005 — Mobile e NFC

**Decisão apoiada:** distinguir fraude no dispositivo, retransmissão de dados de cartão e comprometimento de conta. A base factual está em N03 e no capítulo 4.3.

**Hipóteses de investigação:** operação única com duas distribuições; prestador comum com distribuidores diferentes; reutilização de aplicação legítima por equipes independentes. A semelhança do aplicativo é apenas uma dimensão. Comparar datas, certificados de assinatura documentados, infraestrutura publicada e variantes, sem acessar sistemas dos atores.

**Produto:** ficha por mecanismo com fluxo de vítima, evidências disponíveis, limitações de visibilidade e controles relevantes. Telemetria corporativa pode não cobrir celulares pessoais; registrar essa fronteira em vez de prometer uma regra SIEM universal.

**Gatilho de revisão:** nova análise que relacione variante, distribuição e operador com artefatos verificáveis. **Encerramento possível:** mecanismo compreendido, autoria não resolvida. Uma atribuição nominal não é necessária para orientar prevenção.

### LATAM-006 — Extorsão por abuso administrativo

**Decisão apoiada:** saber se uma intrusão explorou permissões e processos legítimos de administração e quais dependências de recuperação foram afetadas. A base factual está em N04 e no capítulo 4.4.

**Hipóteses:** mesma equipe em mais de um país; operadores diferentes com técnicas comuns; prestador ou manual compartilhado. Nota de resgate, idioma e recurso nativo utilizados podem ser copiados; não são suficientes para fundir os casos.

**Coleta defensiva proposta:** inventário de administração remota, histórico de mudanças de criptografia, identidade e autorização de manutenção em ambiente próprio. Validar se existe retenção para reconstruir a fase anterior ao impacto. Separar reconstrução factual de recomendações posteriores.

**Produto:** linha temporal de acesso, mudança administrativa, impacto e recuperação. Identificar o ponto em que uma ação poderia ter sido diferenciada de manutenção legítima. Sem os logs, produzir requisitos de visibilidade, não afirmar que uma detecção teria funcionado.

### LATAM-007 — Mercado de acesso e BraZetsu

Group-IB atribui BraZetsu a Exilware e descreve sua função no reconhecimento e comercialização de sistemas comprometidos. A pesquisa acompanha versões desde fevereiro de 2026. Em uma etapa, listas de interesse incluem serviços em Brasil, Argentina, México e Chile; versões posteriores aprofundam o foco empresarial brasileiro. Listas de domínios pesquisados não equivalem a organizações comprovadamente comprometidas. [N11]

**Decisão apoiada:** distinguir capacidade de descobrir valor comercial de evidência de venda ou uso do acesso. **Hipóteses:** vendedor também opera; vendedor atende clientes; parte das ofertas é reaproveitada ou não verificada.

**Produto:** relações documentais entre ferramentas, anúncios descritos por pesquisadores e campanhas posteriores, com elos não comprovados explicitamente vazios. Não comprar acessos, testar credenciais nem acessar painéis criminosos. A coleta pública basta para iniciar a modelagem; não autoriza inferir transações ausentes.

### LATAM-010 — Vigilância comercial e sociedade civil

Citizen Lab e R3D documentaram infecções Pegasus no México entre 2019 e 2021, com análise publicada em 2022. O relatório distingue confirmação forense de infecção de identificação do cliente responsável: para os casos recentes descritos naquela publicação, os dados técnicos não permitiam atribuir a um cliente específico da NSO. [N07]

**Decisão apoiada:** separar fornecedor, produto, operador, cliente e mandante. Não converter uma relação comercial em autoria de cada ataque. Não incluir nomes e contatos de vítimas na base pública quando a análise funciona com setor e país.

**Produto:** mapa de alegações e evidências por nível atribucional. Perícia de dispositivos depende de consentimento e especialização; o dossiê não faz diagnóstico de infecção pessoal. **Gatilho de revisão:** nova evidência técnica ou documental capaz de resolver um elo específico, não mera repetição de contexto político.

### LATAM-011 — Continuidade institucional: Costa Rica

Documento do Ministério da Fazenda da Costa Rica descreve o ataque de 18/04/2022, atribuído a Conti, e interrupção de serviços informáticos. A recuperação foi organizada em componentes como infraestrutura crítica, identidades, backups, redes, monitoramento e contingência. É uma fonte institucional para impacto e resposta, não uma perícia completa de autoria. [N10]

**Decisão apoiada:** priorizar serviços e dependências, além de endpoints. **Perguntas:** o que precisa funcionar para arrecadar, importar, exportar e prestar serviços? Quais identidades e integrações são necessárias para restaurar com segurança? Que resultados de recuperação foram testados?

**Produto:** estudo histórico com mapa de dependências e exercício de mesa. Não presumir que a configuração atual do país é a de 2022. O valor do caso está na análise de impacto sistêmico, sem extrapolar a situação para toda a América Central.

### LATAM-015 — Reivindicações e hacktivismo

Este caso começa como **protocolo de validação**, não como nova atribuição factual. Estados propostos: reivindicado; indício de alteração; indisponibilidade observada; acesso confirmado; exposição confirmada; vínculo ao reivindicante corroborado; falso ou reciclado.

Cada transição exige evidência própria. Captura de tela pode comprovar uma postagem, não o ataque. Uma página indisponível pode resultar de manutenção. Dados antigos podem ser reapresentados como novos. Uma campanha ideológica pode ter apoiadores sem relação operacional entre si.

**Produto:** boletim que separe o que foi dito, o que foi observado e o que se pode atribuir. Medir efeito e autenticidade, evitando amplificar propaganda ou publicar dados pessoais obtidos em vazamentos.

<a id="m08"></a>
## 8. Plano de fontes e coleta

### 8.1 Classes e usos

| Classe | Pergunta que atende melhor | Limite típico | Registro obrigatório |
|---|---|---|---|
| Pesquisa técnica original | Como a campanha funcionou? | Visibilidade e amostra do pesquisador | Artefatos citados, período, método |
| Comunicado de vítima | Houve impacto reconhecido? | Pode omitir causa ou alcance | Data, sistema/serviço e formulação exata |
| Fonte policial/judicial | Que medida foi tomada e contra quem? | Investigação não equivale a condenação | Fase, autoridade e escopo |
| CSIRT/órgão técnico | Que alertas e tendências são observados? | Notificação voluntária e cobertura | Denominador e origem dos dados |
| Pesquisa acadêmica/sociedade civil | Que método ou abuso foi demonstrado? | Escopo amostral e consentimento | Método, limitações e validação |
| Catálogo/agregador | Onde encontrar referências e aliases? | Repetição de erros | Fonte original e regra de inclusão |
| Reivindicação pública | O que o suposto ator afirma? | Manipulação, fraude e reaproveitamento | Preservação do contexto; status não confirmado |
| Telemetria autorizada | O que ocorreu no ambiente acompanhado? | Cobertura, retenção e sincronização | Sensor, horário, lacunas e autorização |

CSIRTAmericas oferece um ponto de referência institucional para capacidades e cooperação entre equipes regionais. Isso não significa que todos os serviços sejam públicos nem que o analista individual tenha acesso a dados de membros. [N09]

### 8.2 Consultas de descoberta propostas

São modelos de pesquisa, não buscas continuamente executadas. Ajustar datas e termos ao caso e conferir a publicação original.

| Objetivo | Consulta inicial |
|---|---|
| Atualizar campanha | `"BlindEagle" "2025" "2026" research` |
| Investigar variante | `"JanelaRAT" "Mexico" "Brazil"` |
| Localizar corroborador | `"nome da campanha" "analysis" -site:dominio-original` |
| Encontrar fonte institucional | `"nome da organização" "incidente" "comunicado"` |
| Ampliar idioma | `"campaña" "suplantación" "sector financiero" "país"` |
| Verificar impacto | `"organização" "restablecimiento" "servicios"` |
| Resolver alias | `"rótulo A" "rótulo B" attribution` |
| Encontrar metodologia | `"título do relatório" "methodology" "telemetry"` |

A exclusão de um domínio ajuda a descobrir perspectivas, mas não garante independência. Ler referências e procurar a origem da observação. “Não encontrado” deve registrar consulta, data e escopo, sem virar “não existe”.

### 8.3 Coleta orientada à pergunta

Para cada caso, limitar inicialmente a coleta a três necessidades: fato que muda a decisão; alternativa que pode invalidá-lo; data que estabelece atualidade. Só ampliar quando esses elementos indicarem uma nova pergunta. Isso evita arquivos extensos em que ninguém sabe qual documento sustenta a conclusão.

Registrar também fontes inacessíveis, paywalls e trechos incompletos. Não transformar um resumo de busca em leitura integral. Capturar metadados e trechos necessários para auditoria, respeitando limites de reprodução; o produto deve ser análise própria com referências.

<a id="m09"></a>
## 9. Modelo de dados e grafo de evidências

### 9.1 Núcleo mínimo

| Objeto | Campos obrigatórios | Regra de validação |
|---|---|---|
| Entidade | ID, tipo, nome, origem do nome, status | Nome não é chave única |
| Fonte | ID, URL, título, editor, data, acesso | Registrar migração e versão |
| Afirmação | ID, proposição, fonte, trecho/localização, avaliação | Uma proposição por registro |
| Relação | Origem, destino, tipo, intervalo, afirmações de suporte | Sem suporte não entra como confirmada |
| Evento | Tipo, início/fim, local, campanha, status | Desconhecido é valor permitido |
| Caso | Pergunta, hipóteses, consumidor, evidências, decisão | Encerramento exige justificativa |
| Observável | Tipo, valor, origem, primeira/última observação | Não confundir com indicador malicioso |
| Indicador | Observável, contexto, validade, confiança, ação | Precisa de interpretação e revisão |
| Detecção proposta | Hipótese, dados, lógica, falsos positivos, teste | Status de teste explícito |

### 9.2 Exemplo preenchido de afirmação

```json
{
  "claim_id": "LATAM-C007",
  "subject": "FamousSparrow",
  "predicate": "atividade_regional_reportada",
  "object": "America do Sul",
  "observation_window": "2026-04/2026-09",
  "source_id": "N01",
  "evidence_type": "relatorio_tecnico_do_fornecedor",
  "assessment": "continuidade descrita na janela; paises nao inferidos deste trecho",
  "reviewed_on": "2026-11-28",
  "independent_validation": false
}
```

O exemplo é um registro analítico local, não uma exportação STIX validada. Para interoperabilidade, mapear depois para o padrão escolhido e validar contra sua versão oficial. Não declarar conformidade com um formato apenas porque o JSON é sintaticamente válido.

### 9.3 Semântica do grafo

Um grafo útil permite abrir a fonte de cada aresta. Deve distinguir `usa`, `distribui`, `possivel_sobreposicao`, `alias_publicado_por`, `reivindica`, `atinge` e `contradiz`. Evitar uma aresta genérica `relacionado` quando ela esconde a natureza do vínculo.

A temporalidade precisa existir na relação, não apenas no nó. Uma infraestrutura pode ser controlada por entidades distintas ao longo do tempo. Um alias pode refletir a taxonomia de um fornecedor em um período e ser revisto depois. Fusões de entidades precisam ser reversíveis, preservando os IDs anteriores e a justificativa.

**Princípio de apresentação:** mostrar lacunas e contradições como informação útil. Um nó sem país conhecido não deve ganhar um país por conveniência visual. Uma aresta pontilhada deve ter uma definição formal na legenda, não apenas sugerir incerteza estética.

<a id="m10"></a>
## 10. Método analítico e controle de qualidade

### 10.1 Cinco perguntas antes de publicar

1. Qual decisão este produto apoia e quem a toma?
2. Qual afirmação central é observada, e qual é inferida?
3. Que hipótese alternativa explica os mesmos sinais?
4. O que poderia mudar a conclusão?
5. O leitor consegue reconstruir a cadeia de evidências?

### 10.2 Matriz de hipóteses sem falsa precisão

| Evidência | H1: mesmo operador | H2: serviço comum | H3: reutilização independente |
|---|---|---|---|
| Mesmo RAT público | Compatível, pouco discriminante | Compatível | Compatível |
| Mesmo idioma | Compatível, pouco discriminante | Compatível | Compatível |
| Administração exclusiva contínua demonstrada | Favorece | Pode enfraquecer, conforme escopo | Enfraquece |
| Componente disponível antes das campanhas | Não exclui | Não exclui | Favorece possibilidade |
| Cadeias distintas com componente pago comum | Não exclui | Favorece | Depende da disponibilidade |

Esta é uma matriz de raciocínio, não uma conclusão sobre um ator específico. Não somar sinais dependentes como se fossem testes independentes. Múltiplos atributos extraídos do mesmo componente podem constituir uma única evidência efetiva.

### 10.3 Controle de qualidade editorial

- Nacionalidade civil, base operacional, idioma e país de alvo têm campos separados.
- Todo número informa unidade, janela, cobertura e fonte.
- “Ativo” exige período; “atual” exige revisão recente da atividade, não apenas do artigo.
- Fonte primária não significa infalível; divergências internas são preservadas.
- Alegação, tentativa, execução, comprometimento e impacto têm estados distintos.
- Ausência de detecção não equivale a ausência de evento quando falta cobertura.
- Contradições alteram a confiança; não são removidas para manter uma narrativa limpa.
- Novos países em configuração indicam interesse potencial até haver evidência de campanha ou vítima.
- Ferramentas legítimas e marcas imitadas não são descritas como cúmplices.
- Atualizações indicam o que mudou e quais decisões anteriores são afetadas.

### 10.4 Revisão de estimativas

Confiança alta deve ser restrita à proposição que recebeu bom suporte. “O relatório descreve a campanha” pode ter alta confiança; “a atribuição está independentemente confirmada” não decorre disso. Probabilidade e confiança são dimensões diferentes. Evitar percentuais quando não houver calibração ou base quantitativa.

Ao revisar uma estimativa, manter a anterior com data, registrar a nova evidência e explicar a mudança. Isso permite avaliar o processo analítico. Apagar a conclusão antiga destrói aprendizado e dificulta auditoria.

<a id="m11"></a>
## 11. Do contexto à decisão defensiva

A sequência proposta é **pergunta → cenário → comportamento → evidência necessária → hipótese de detecção → teste → decisão → revisão**. Ela pode apoiar uma futura integração com seu método de contexto, mas esta edição não afirma aderência formal a uma especificação TCEM que não foi reavaliada aqui.

| Cenário | Dados necessários | Hipótese de busca | Alternativa legítima | Resultado útil |
|---|---|---|---|---|
| Distribuição por mensagem | Correio, downloads, processos | Encadeamento incomum após isca institucional | Instalador autorizado | Confirmar sequência ou apontar logs ausentes |
| Abuso de RMM | Inventário e sessões administrativas | Uso fora do fluxo de aprovação | Suporte emergencial | Identificar autorização e escopo |
| Mudança de criptografia | Auditoria administrativa e gestão de chaves | Alteração não prevista e perda de acesso | Migração legítima | Delimitar impacto e recuperação |
| Roubo de sessão | Identidade, dispositivo e aplicação | Mudança de contexto com acesso sensível | Viagem ou proxy corporativo | Priorizar revisão de sessão e recursos |
| Coleta de correio | Auditoria de acesso e exportação | Padrão incompatível com função do usuário | Arquivamento ou migração | Identificar dados potencialmente expostos |
| Credenciais de aplicação | Cofre, uso de segredos e serviços | Uso fora do consumidor esperado | Rotação ou integração nova | Identificar dependências e responsáveis |
| Fraude mobile | Telemetria consentida e eventos financeiros | Correlação entre instalação suspeita e fraude | Operação autorizada | Separar mecanismo e visibilidade |
| Alegação de vazamento | Comunicados e validação documental | Dados alegados correspondem ao evento? | Material antigo ou público | Classificar autenticidade sem redistribuir dados |

**Estados de maturidade de detecção:** ideia; especificada; implementada; testada com dados sintéticos; testada com dados autorizados representativos; implantada; monitorada; retirada. Nenhuma hipótese deste material deve ser anunciada como regra validada.

Um teste útil inclui pelo menos um caso esperado, um caso legítimo semelhante e uma condição de dado ausente. Documentar timezone, fontes e chaves de correlação. Uma busca que depende de campo inexistente não fornece cobertura apenas por estar escrita.

**Mapeamento ATT&CK:** acrescentar IDs somente após confirmar a definição e o procedimento concreto na versão consultada. Um nome de ferramenta não determina automaticamente todas as técnicas que ela pode executar. O objetivo é comunicar comportamento, não maximizar a quantidade de quadrados coloridos.

<a id="m12"></a>
## 12. Catálogo de produtos de inteligência

| Produto | Pergunta atendida | Conteúdo mínimo | Critério de conclusão |
|---|---|---|---|
| Nota executiva | O que muda na decisão? | Julgamento, evidência, impacto, incerteza, ação | Decisor entende a escolha |
| Ficha de ator | O que sabemos sobre a unidade analítica? | Definição, aliases, fontes, tempo e limites | Rótulo rastreável |
| Ficha de campanha | O que ocorreu neste conjunto de eventos? | Objetivo, período, cadeia e vítimas/alvos | Escopo delimitado |
| Avaliação de atribuição | Quais relações são sustentáveis? | Hipóteses, evidências e alternativas | Conclusão calibrada |
| Boletim regional | O que mudou na cobertura recente? | Eventos novos, correções e lacunas | Não recicla histórico como novidade |
| Nota de mecanismo | Como o dano pode acontecer? | Processo, sinais, limites e decisões | Não depende de nome de ator |
| Pacote de hunting | O que buscar no ambiente? | Hipótese, dados, busca e falsos positivos | Reprodutível e autorizado |
| Requisito de telemetria | O que falta observar? | Campos, retenção, cobertura e finalidade | Lacuna mensurável |
| Estudo de impacto | Quais serviços dependem do ativo? | Cadeia de dependências e recuperação | Prioridade operacional clara |
| Aviso sobre indicador | Qual ação justifica este observável? | Contexto, origem, validade e revisão | Não é lista sem interpretação |
| Revisão de intervenção | O que mudou após uma operação? | Antes/depois e hipóteses de continuidade | Não confunde marca e capacidade |
| Correção editorial | O que estava errado ou incompleto? | Antes/depois, motivo e produtos afetados | Propagação do erro interrompida |

**Formato sugerido da nota executiva:** título factual; pergunta; julgamento principal; dois ou três fundamentos; alternativa relevante; implicação; recomendação; gatilho de revisão. O anexo técnico carrega detalhes suficientes para auditoria, sem obrigar o decisor a lê-los para entender a conclusão.

**Cadência proposta, não agendada:** triagem curta durante dias de trabalho; revisão semanal da carteira; síntese mensal por setor; revisão trimestral de hipóteses e cobertura. Alertas excepcionais exigem relevância para um consumidor definido, e não apenas um título chamativo.

<a id="m13"></a>
## 13. Arquitetura proposta para APT4ALL

Esta é uma proposta pronta para avaliação, não uma implementação no repositório atual. A auditoria original permanece vinculada ao commit histórico da Parte II.

| Módulo proposto | Dados | Interface útil |
|---|---|---|
| Catálogo de entidades | Tipos, nomes e IDs estáveis | Busca com filtros de tipo e estado |
| Campanhas | Períodos, países, setores e relações | Linha temporal e ficha de campanha |
| Evidências | Afirmações, fontes e contradições | Clique na conclusão abre suporte |
| Atribuição | Aliases e sobreposições por fornecedor | Comparação sem fusão automática |
| Países | Cobertura documental e lacunas | Mapa de evidência, sem ranking inventado |
| Casos | Perguntas, hipóteses e tarefas | Quadro de investigação e decisões |
| Detecção | Hipóteses e estado de validação | Filtro por telemetria e maturidade |
| Fontes | Tipo, acesso, dependência e atualização | Bibliografia verificável |
| Mudanças | Correções, versões e revisões | Histórico editorial |
| Qualidade | Campos ausentes e inconsistências | Fila de revisão, não punição por falta de dados |

### Backlog de implementação sugerido

| Ordem | Mudança | Aceitação |
|---|---|---|
| 1 | Separar origem atribuída e países-alvo | Filtro Brasil não mistura ambos |
| 2 | Criar tipo de entidade | Malware não aparece na contagem de grupos |
| 3 | Registrar fonte em cada alias | Equivalência tem fornecedor e período |
| 4 | Separar data editorial e observação | Fichas históricas não parecem atuais |
| 5 | Adicionar estado de validação | Não corroborado fica visível |
| 6 | Permitir contradições | Duas fontes divergentes coexistem |
| 7 | Diferenciar configurações e vítimas | Banco em lista-alvo não vira incidente confirmado |
| 8 | Exibir fontes inacessíveis | Leitura parcial é identificada |
| 9 | Implementar revisão reversível | Fusão pode ser desfeita sem perder IDs |
| 10 | Adicionar exportação com versão | Consumidor sabe qual edição recebeu |
| 11 | Incluir casos LATAM | Pergunta ligada a evidência e resultado |
| 12 | Criar revisão de indicadores | Expiração contextual evita bloqueio permanente indevido |

**Visual:** navegação por pergunta, país, setor e mecanismo. Cor representa status de evidência com legenda explícita. Evitar aparência de radar operacional se o conteúdo é curadoria documental. Mostrar “observado em”, “publicado em” e “revisado em” no cabeçalho de cada ficha.

**Governança editorial:** uma proposta de alteração entra com fonte e justificativa; recebe revisão; gera registro de mudança; depois atualiza os produtos dependentes. As regras devem permitir corrigir uma atribuição sem apagar o histórico da fonte que a propôs.

<a id="m14"></a>
## 14. Operação, cronograma e prioridades

### 14.1 Primeiro ciclo de 30 dias

| Período | Trabalho | Resultado verificável |
|---|---|---|
| Dias 1–5 | Corrigir datas, tipos e aliases prioritários | Inventário sem confusões essenciais |
| Dias 6–10 | Aprofundar JanelaRAT e FamousSparrow | Duas notas com hipóteses e lacunas |
| Dias 11–15 | Trabalhar mobile e extorsão | Duas fichas de mecanismo e requisitos defensivos |
| Dias 16–20 | Revisar BlindEagle e ecossistema de acesso | Matriz de relações e alternativas |
| Dias 21–25 | Associar achados a um consumidor/setor | Perguntas e telemetria alinhadas |
| Dias 26–30 | Revisão crítica e publicação | Síntese regional com correções e próximos gatilhos |

O cronograma é proposta de execução. Não pressupõe disponibilidade de logs, acesso comercial ou uma equipe já contratada. Para uma pessoa, limitar a dois casos aprofundados por vez e reservar parte da capacidade para revisão e organização.

### 14.2 Critérios de prioridade sem pontuação arbitrária

Começar por uma decisão urgente com boa possibilidade de obter evidência. Em seguida, corrigir afirmações que propagam erro para muitos produtos. Depois, investir em perguntas que conectem casos ou revelem dependências de alto impacto. Reduzir prioridade quando não há consumidor, evidência discriminante acessível ou mudança plausível de decisão.

| Situação | Ação |
|---|---|
| Alto impacto plausível, baixa evidência | Investigar e comunicar incerteza; não afirmar comprometimento |
| Boa evidência, baixa relevância ao consumidor | Arquivar com contexto; evitar alerta desnecessário |
| Vários casos dependem de um alias duvidoso | Priorizar revisão do alias |
| Dado novo contradiz julgamento central | Reabrir caso e atualizar produtos dependentes |
| Mesma notícia reaparece sem evidência nova | Marcar republicação |
| Falta telemetria mas há pergunta útil | Produzir requisito de coleta |

### 14.3 Responsabilidades mínimas

Uma pessoa pode assumir mais de um papel, mas deve distinguir os momentos: coleta registra; análise interpreta; revisão testa; operação decide; publicação comunica. Quando não houver revisor independente, fazer uma segunda passagem voltada exclusivamente a tentar refutar a conclusão e identificar dependências de fonte.

### 14.4 Medidas de qualidade

Acompanhar cobertura de fontes originais; proporção de relações com período; número de contradições resolvidas; tempo entre nova evidência e revisão; decisões apoiadas; casos encerrados por falta de evidência discriminante; detecções testadas versus apenas propostas. Não usar contagem de atores como indicador principal de maturidade.

<a id="m15"></a>
## 15. Exercícios e modelos preenchíveis

### 15.1 Exercício: uma postagem reivindica ataque

**Material:** captura pública de reivindicação, notícia e eventual comunicado institucional. **Tarefa:** separar evidência da postagem, evidência do evento, prova de acesso e autoria. **Resposta esperada:** uma classificação por dimensão, com lacunas, sem baixar ou redistribuir dados pessoais vazados. **Falha crítica:** atribuir comprometimento só pela postagem.

### 15.2 Exercício: duas campanhas usam o mesmo RAT

**Material:** descrições técnicas públicas com datas e cadeias distintas. **Tarefa:** testar operador único, fornecedor comum e reutilização independente. **Resposta esperada:** matriz de atributos discriminantes e não discriminantes. **Falha crítica:** fundir atores pelo payload.

### 15.3 Exercício: dois relatórios têm números diferentes

**Material:** medidas de anúncios, detecções e incidentes. **Tarefa:** identificar unidade, denominador, período e dependência. **Resposta esperada:** tabela que preserve comparabilidade e explique por que certas somas não fazem sentido. **Falha crítica:** criar ranking único com métricas incompatíveis.

### 15.4 Exercício: regra sem telemetria

**Material:** hipótese defensiva e inventário fictício de logs. **Tarefa:** demonstrar se os campos necessários existem e quais falsos positivos ocorreriam. **Resposta esperada:** estado “não testável com os dados atuais” quando apropriado. **Falha crítica:** anunciar cobertura porque uma regra foi escrita.

### 15.5 Modelo de abertura de caso

```text
ID / título:
Consumidor e decisão:
Pergunta principal:
Período e geografia:
Hipóteses concorrentes:
Afirmações já sustentadas:
Evidência discriminante necessária:
Fontes acessíveis e dependências:
O que está fora do escopo:
Critério de encerramento:
Gatilho de revisão:
Estado e responsável:
```

### 15.6 Modelo de registro de correção

```text
ID da afirmação/produto:
Formulação anterior:
Nova evidência:
Formulação revisada:
Motivo e impacto:
Confiança antes/depois:
Produtos e relações afetados:
Data e responsável pela revisão:
```

### 15.7 Modelo de requisito de hunting

```text
Cenário e decisão apoiada:
Comportamento esperado:
Fonte técnica e janela observada:
Dados e campos necessários:
Cobertura e retenção disponíveis:
Explicações legítimas concorrentes:
Teste positivo / teste negativo / dado ausente:
Resultado e limitações:
Ação operacional e responsável:
Status de validação:
```

<a id="m16"></a>
## 16. Bibliografia nova, cobertura e limitações

| ID | Fonte consultada | Recorte utilizado e acesso |
|---|---|---|
| N01 | [ESET — APT Activity Report Q2 2026–Q3 2026](https://web-assets.esetstatic.com/blog/en/papers/threat-reports/eset-apt-activity-report-q2-2026-q3-2026.pdf) | PDF aberto; seção pertinente sobre FamousSparrow e janela abril–setembro examinada; não auditoria integral do relatório |
| N02 | [Check Point — Blind Eagle targets Colombia, 10/03/2025](https://blog.checkpoint.com/research/the-growing-danger-of-blind-eagle-one-of-latin-americas-most-dangerous-cyber-criminal-groups-targets-colombia/) | Publicação original aberta; comportamento e ressalva sobre a CVE |
| N03 | [ESET — New NGate variant hides in a trojanized NFC payment app, 21/04/2026](https://www.eset.com/blog/en/research/new-ngate-variant-hides-in-a-trojanized-nfc-payment-app/) | Conteúdo técnico aberto; foco brasileiro e limite da hipótese de IA |
| N04 | [Kaspersky — Prints of darkness, 21/07/2026](https://www.kaspersky.com/about/press-releases/prints-of-darkness-hackers-printing-demands-during-ransomware-campaigns-across-latin-america-kaspersky) | Comunicado primário sobre incidentes de maio–junho; [relatório técnico associado](https://securelist.com/new-extortion-scheme-printers-bitlocker/120718/) também localizado |
| N05 | [Recorded Future — Latin America and the Caribbean Cybercrime Landscape](https://www.recordedfuture.com/research/latin-america-and-the-caribbean-cybercrime-landscape) | Corpo aberto; metodologia de blogs e divergência 128/130 preservadas |
| N06 | [CrowdStrike — 2025 Latin America Threat Landscape Report](https://www.crowdstrike.com/en-us/resources/reports/latam-threat-landscape-report/) | Página de apresentação aberta; métricas 2023–2024, não leitura integral de relatório restrito |
| N07 | [Citizen Lab — New Pegasus Spyware Abuses Identified in Mexico, 02/10/2022](https://citizenlab.ca/research/new-pegasus-spyware-abuses-identified-in-mexico/) | Análise histórica 2019–2021; limites de atribuição ao cliente |
| N08 | [CERT.br — Sobre as estatísticas](https://stats.cert.br/sobre/) | Método e limites de notificações voluntárias; consulta em 28/11/2026 |
| N09 | [CSIRTAmericas — portal institucional](https://www.csirtamericas.org/en) | Referência de cooperação institucional; não afirma acesso a serviços restritos |
| N10 | [Ministério da Fazenda da Costa Rica — documento de novembro de 2023](https://www.hacienda.go.cr/docs/CostaRicaNov2023OC.PDF) | Seção “2022 Cyberattack”, páginas impressas 123–124; descrição institucional de impacto e recuperação |
| N11 | [Group-IB — Anatomy of BraZetsu, 31/08/2026](https://www.group-ib.com/blog/brazetsu-ai-enhanced-iab-marketplace/) | Fonte anterior reaberta; evolução e distinção entre lista de interesse e vítimas |

**Controle de acesso:** links e trechos foram verificados nos limites descritos. Não foi executada análise de malware, coleta ativa em infraestrutura de terceiros, aquisição de dados clandestinos ou contato com atores. Produtos, cadências, regras e arquitetura são propostas, salvo quando explicitamente indicados como executados.

**Cobertura temporal:** esta edição foi consolidada em 28/11/2026. Ela inclui evidências históricas e pesquisas de 2026, mas não certifica a situação corrente de todos os atores. A base APT4ALL continua representando o snapshot original; esta rodada não auditou o estado atual do GitHub.

**Cobertura geográfica:** a matriz evidencia lacunas, sobretudo países menores e parte do Caribe. Não há ranking nacional de segurança nem estimativa de total real de incidentes. Fontes comerciais têm perspectivas próprias; relatos institucionais e forenses respondem a perguntas diferentes.

**Como as partes se relacionam:** os anexos preservam o conteúdo anterior para consulta e rastreabilidade. Quando um anexo diz que o relatório ESET 2026 está pendente ou que BlindEagle está apoiado apenas na base de 2024, prevalece a atualização do capítulo 4. As demais pendências não foram automaticamente encerradas pela consolidação.


---

<a id="m17"></a>
## 17. Expansão regional — edição 4.0, 29/11/2026

Esta rodada acrescenta três casos, aprofunda Grandoreiro e introduz um método de comparação longitudinal. A carteira passa de 16 para **19 casos**, sem contar famílias e operadores como se fossem unidades equivalentes. Os capítulos anteriores preservam a consolidação de 28/11; este capítulo e os seguintes acrescentam as revisões posteriores.

### 17.1 Mudanças que alteram a investigação

| Assunto | Situação anterior | Evidência acrescentada | Decisão revisada |
|---|---|---|---|
| Grandoreiro | Comparação após intervenção proposta | IBM descreve campanhas de 2025; Acronis descreve campanha e telemetria de 2026 | Continuidade da família sustentada; continuidade das pessoas permanece aberta |
| Peru/mobile | Cobertura concentrada em casos brasileiros | Pesquisa de evolução de Zanubis até 2025 | Abrir caso peruano próprio, sem importar a atribuição brasileira |
| Serviços criminosos | Ênfase em malware e acesso empresarial | iServer/Kaerb documenta relação entre aparelhos, credenciais e serviços | Incluir funções comerciais e eventos processuais separados |
| Espionagem | FamousSparrow, Machete, Poseidon e Earth Krahang | Careto com retorno documentado a organização latino-americana | Abrir caso histórico de recorrência, sem afirmar atividade atual |
| Medição de intervenções | Recomendações gerais | Comparação aplicada a Grandoreiro e iServer | Medir infraestrutura, ferramenta, serviço e operador separadamente |

A força dessa ampliação está na diversidade de unidades observadas. Um caso trata de uma família distribuída por mais de um cluster; outro, de um serviço comercial investigado pelas autoridades; outro, de atribuição técnica longitudinal. Não existe um único teste de “grupo ativo” que sirva para todos.

<a id="m18"></a>
## 18. LATAM-012 aprofundado — Grandoreiro após 2024

### 18.1 Evidências acrescentadas

**IBM X-Force:** descreve campanhas entre 19/02 e 20/03/2025 com entrega de Grandoreiro a usuários no México e na Costa Rica. O fornecedor acompanha pelo menos três distribuidores; dois são Hive0148 e Hive0149. Os distingue por atributos da cadeia de infecção, temas, alvos e indicadores. O relatório apresenta o modelo MaaS como provável, não como fato comercial integralmente demonstrado. [N12]

**Acronis:** a publicação de 19/08/2026 descreve campanha observada em maio e telemetria de junho de 2026, com concentração no México. Documenta abuso de aplicação legítima para carregamento de código malicioso. A origem por spam é apresentada com confiança moderada, pois o vetor inicial da amostra não foi conclusivamente confirmado. [N13]

**Forcepoint:** descreve outra campanha voltada a usuários no México, Argentina e Espanha, com temas fiscais. A página aberta informa atualização em 02/10/2025, enquanto o resultado de busca apresenta publicação em março. Registrar ambas as funções temporais, sem tratar a atualização editorial como novo ataque. [N14]

### 18.2 Julgamento atualizado

**Há evidência publicada de campanhas com Grandoreiro posteriores à intervenção de 2024.** Isso sustenta continuidade da família nas janelas documentadas. Não prova que todos os responsáveis originais continuaram operando, que a intervenção foi inútil ou que os mesmos distribuidores aparecem em todas as fontes.

Confiança alta quanto à existência de relatos técnicos posteriores; confiança não atribuída à identidade comum dos operadores entre esses relatos. A escala global antes/depois não foi estimada aqui: os fornecedores têm coberturas diferentes, e observações de campanha não formam uma série estatística comparável automaticamente.

### 18.3 Matriz comparativa pronta para coleta

| Dimensão | IBM | Acronis | Forcepoint | Interpretação permitida |
|---|---|---|---|---|
| Unidade | Campanhas e cluster de distribuição | Campanha/amostra e telemetria | Campanha | Comparar unidades explicitamente |
| Janela | Fevereiro–março de 2025 | Maio/junho de 2026 | Período exato não extraído nesta rodada | Não ordenar só pela publicação |
| Países usados nesta análise | México e Costa Rica | México em destaque | México, Argentina e Espanha | País-alvo não é origem |
| Família | Grandoreiro | Grandoreiro | Grandoreiro | Família comum não prova operador comum |
| Papel do distribuidor | Distinguido pelo fornecedor | Autoria comum não resolvida aqui | Autoria comum não resolvida aqui | Não criar alias por payload |
| Vetor | Phishing descrito | Origem por spam com incerteza explícita | Phishing descrito | Não apagar diferenças de confiança |

### 18.4 Perguntas que permanecem abertas

1. Quais atributos persistem ao remover da comparação o próprio código da família?
2. A distribuição converge temporalmente ou usa apenas serviços comuns?
3. As mudanças refletem novos clientes, nova versão, mudança de equipe ou visibilidade do pesquisador?
4. Os dados disponíveis demonstram perda de capacidade, deslocamento geográfico ou apenas mudança de infraestrutura?
5. Existe evidência independente de consequência financeira, além da capacidade descrita do malware?

**Próximo produto:** nota longitudinal com uma página de conclusões e um anexo comparativo. **Critério de encerramento:** resolver a continuidade da família na janela escolhida, deixando autoria e escala como perguntas separadas se faltar evidência. Não é necessário atribuir os três relatórios a uma única organização para produzir uma conclusão útil.

<a id="m19"></a>
## 19. Novos casos LATAM-017 a LATAM-019

### 19.1 LATAM-017 — Careto / The Mask

**Base factual:** Kaspersky, em 12/12/2024, atribui com confiança média a alta atividades a Careto/The Mask. A pesquisa liga ataques de 2019 e 2022 a uma organização latino-americana também atingida historicamente. Inclui atividade no início de 2024 sem estabelecer, para essa observação, a mesma geografia. A comparação considera artefatos e procedimentos, além de recorrência de alvo. [N15]

**Unidade:** cluster de espionagem e campanhas históricas. **Origem:** não estabelecida aqui. Não transformar uso de espanhol ou notícia sobre possível patrocinador em atribuição estatal própria.

**Pergunta prioritária:** o que sustenta continuidade de operador, em vez de simples reutilização de ferramentas ou retorno de outro ator ao mesmo alvo?

**Hipóteses concorrentes:** H1, continuidade da mesma unidade operacional; H2, sucessão ou transferência de ferramentas; H3, atribuição parcialmente correta em campanhas distintas. A recorrência da vítima favorece investigação, mas não decide sozinha.

**Produto esperado:** matriz de evidências por campanha, com os fundamentos da confiança do fornecedor e alternativas ainda compatíveis. **Valor defensivo:** organizações atingidas no passado podem precisar de revisão longitudinal de acesso e exposição; isso não implica afirmar persistência atual.

**Gatilho de revisão:** relatório técnico novo com janela identificável. “Anos de silêncio público” não será usado como sinônimo de inatividade.

### 19.2 LATAM-018 — Zanubis e fraude mobile no Peru

**Base factual:** Kaspersky descreve evolução de Zanubis desde 2022, com novas amostras em janeiro de 2025 e foco em usuários de serviços financeiros peruanos. O relatório trata a operação a partir do Peru como provável, sustentada por indícios regionais; não apresenta nacionalidade civil como fato comprovado. As campanhas mudam marcas imitadas e escopo de aplicativos-alvo. [N16]

**Unidade:** família Android, variantes e campanhas. **Pergunta:** a especialização local permite distinguir desenvolvimento, distribuição e execução da fraude?

**Hipóteses:** operação integrada local; desenvolvedor local com distribuidores distintos; adaptação regional por atores de localização desconhecida. Conhecimento de instituições locais pode ser adquirido sem presença física no país.

**Coleta proposta:** comparar, a partir de relatórios públicos, data, marca imitada, mecanismo de interação com aplicativos e evidência de resultado. Não presumir que um banco foi invadido porque seus clientes ou sua marca foram alvo.

**Produto esperado:** ficha peruana de mecanismo de fraude, com fronteiras entre aplicativo, conta e instituição. **Critério de encerramento:** mecanismo e janela delimitados; atribuição geográfica continua probabilística quando essa for a formulação da evidência.

**Ligação com LATAM-005/014:** comparação taxonômica, não associação operacional. Zanubis e NGate não viram a mesma operação porque ambos atingem dispositivos Android ou exploram confiança do usuário.

### 19.3 LATAM-019 — iServer / Operação Kaerb

**Base institucional:** comunicado da Fiscalía do Equador de 19/09/2024 descreve iServer como serviço usado em fraude relacionada a celulares e registra cooperação entre Argentina, Chile, Colômbia, Equador, Peru e Espanha. Relata medidas investigativas e interrupção de infraestrutura. Esses países descrevem cooperação e alcance do caso; não são nacionalidades de todos os participantes. [N17]

**Atualização processual:** o Ministério Público Fiscal argentino publicou em 12/11/2025 notícia sobre cinco condenações por 4.245 casos de fraude informática no processo ali descrito. Essa contagem não deve ser somada à estimativa global divulgada anteriormente, nem as condenações estendidas a todas as pessoas mencionadas na operação internacional. [N18]

**Unidade:** plataforma, serviço, operadores, revendedores e eventos processuais. **Pergunta:** quais funções foram demonstradas e quais capacidades foram afetadas pela intervenção?

**Análise proposta:** separar furto/perda do aparelho, tentativa de obtenção de credenciais, acesso à conta e revenda. Uma pessoa ou loja não deve ser associada ao esquema apenas por trabalhar com reparo de celulares. Vínculos precisam de evidência individualizada e pertinente.

**Produto esperado:** mapa funcional com fonte por relação e cronologia institucional. Não reproduzir tutoriais da plataforma, entrar em contato com participantes ou testar serviços. A investigação documental deve explicar o ecossistema e seus efeitos sem operacionalizar a fraude.

**Critério de encerramento:** distinguir o que foi investigado, interrompido e julgado, preservando jurisdição e período. O estado atual do serviço não foi verificado nesta edição.

<a id="m20"></a>
## 20. Geografia operacional: seis recortes aprofundados

Os recortes abaixo combinam evidência já citada e perguntas propostas. Não são rankings de risco. “País” precisa ser acompanhado do papel: alvo, local de infraestrutura, localização atribuída do operador, jurisdição processual ou origem de uma fonte.

| Recorte | Evidência que ganhou profundidade | Pergunta operacional | Erro a impedir |
|---|---|---|---|
| Peru | Zanubis; participação em Kaerb | Quais danos dependem do dispositivo, da conta ou do serviço criminoso? | Generalizar provável base peruana a todos os participantes |
| México | Diferentes relatos de Grandoreiro | Os casos pertencem à mesma distribuição ou apenas usam a mesma família? | Fundir atores por país e payload |
| Costa Rica | Campanhas Grandoreiro de 2025 somadas ao estudo de impacto de 2022 | Como distinguir exposição do usuário de indisponibilidade institucional? | Usar dois eventos diferentes como prova de uma cadeia comum |
| Argentina | Desfecho processual em Kaerb; campanha financeira em outro relatório | Que papéis e eventos têm comprovação institucional? | Aplicar condenações a um ecossistema inteiro |
| Chile e Equador | Participação em investigação transnacional | Que evidências relacionam cada jurisdição à função investigada? | Usar “operação em seis países” como taxa de vitimização |
| LATAM sem país identificado | Caso Careto | Qual detalhe geográfico a fonte realmente permite afirmar? | Escolher um país por contexto ou conveniência cartográfica |

### 20.1 Modelo de cartão geográfico

Para cada menção, registrar: entidade; país ou região; papel geográfico; período; fonte; precisão; inferência envolvida; o que não se pode concluir. Uma organização multinacional pode exigir mais de uma linha. Sede, operação afetada e localização do usuário são campos distintos.

**Exemplo analítico:** “México — concentração de detecções na amostra de um fornecedor — junho de 2026” é uma afirmação diferente de “México — principal alvo mundial da família”. A segunda exigiria cobertura e comparabilidade que a primeira não fornece.

### 20.2 Lacunas que continuam abertas

Paraguai, Uruguai, Bolívia, vários países centro-americanos e parte do Caribe ainda não têm tratamento equivalente. Esta expansão melhora alguns recortes, mas não preenche a região inteira. A prioridade deve combinar necessidade do consumidor e evidência acessível, em vez de tentar colorir todos os países no mapa.

Para países com pouca publicação, procurar fontes institucionais, avisos setoriais e registros de impacto. A ausência de documentação pública é uma característica da cobertura, não evidência de segurança. Evitar importar estatísticas de um país vizinho para preencher lacunas.

<a id="m21"></a>
## 21. Como avaliar o efeito de uma intervenção

Este protocolo é elaboração analítica para aplicar aos casos. Não estima o efeito de operações policiais específicas sem dados compatíveis.

### 21.1 Seis unidades de resultado

| Unidade | Pergunta | Evidência adequada | Inferência indevida |
|---|---|---|---|
| Infraestrutura | O recurso deixou de servir à operação? | Observação publicada e período | Um domínio indisponível significa fim do grupo |
| Ferramenta | O software continuou sendo distribuído? | Novas campanhas tecnicamente sustentadas | Uma amostra antiga reenviada prova continuidade |
| Serviço | A oferta e a entrega permaneceram? | Registros independentes e delimitados | Um anúncio prova uma venda |
| Operador | A mesma equipe continuou? | Atribuição com elementos específicos | Mesma família significa mesmas pessoas |
| Impacto | Houve mudança no dano observado? | Série comparável e metodologia estável | Menos notícias significa menos vítimas |
| Justiça | Qual medida ou decisão ocorreu? | Fonte institucional e escopo processual | Prisão equivale a condenação universal |

### 21.2 Linha temporal de comparação

Definir uma janela anterior e outra posterior com a mesma unidade de análise. Registrar mudanças de cobertura, critérios de agrupamento e acesso às fontes. Se as séries não forem compatíveis, produzir conclusão qualitativa: “há campanhas posteriores”, por exemplo, em vez de “a operação reduziu X%”.

Incluir explicações alternativas: deslocamento de infraestrutura; troca de marca; redistribuição por clientes; redução de visibilidade; reutilização independente; mudança de objetivo. Não é necessário aceitar todas como igualmente prováveis, mas é necessário examinar as que explicam os dados.

### 21.3 Aplicação aos casos desta edição

**Grandoreiro:** a continuidade da família pode ser documentada por relatórios posteriores. A continuidade de pessoas, escala e estrutura comercial não decorre automaticamente desses relatórios. O produto deve separar as conclusões.

**iServer:** eventos institucionais permitem descrever investigação e desfecho de um processo. Não permitem afirmar que toda capacidade equivalente deixou de existir. A conclusão deve delimitar serviço, acusados, jurisdição e momento, sem extrapolar para todos os mercados relacionados.

**Careto:** uma lacuna de publicação pode ser seguida por pesquisa retrospectiva. “Retorno público” e “retomada operacional” precisam de evidências diferentes. Essa distinção evita narrativas artificiais de desaparecimento e renascimento.

<a id="m22"></a>
## 22. Evidências negativas, contradições e pesquisa reproduzível

### 22.1 Quatro resultados diferentes de uma busca

| Resultado | Significado | Registro necessário |
|---|---|---|
| Não localizado | A pesquisa realizada não encontrou material | Consultas, período e fontes examinadas |
| Não disponível | Foi localizado, mas o conteúdo não pôde ser lido | URL, obstáculo e trecho acessível |
| Não observado | Um sensor ou pesquisador não registrou o evento | Cobertura, retenção e janela |
| Refutado | Evidência incompatível com a proposição foi obtida | Afirmação exata e razão da incompatibilidade |

Nenhum dos três primeiros equivale automaticamente ao quarto. A distinção deve aparecer na ficha, não ficar apenas nas notas do analista.

### 22.2 Registro mínimo da sessão de pesquisa

```text
Sessão e data:
Caso e pergunta:
Consultas utilizadas:
Fontes originais abertas:
Fontes derivadas localizadas:
Recorte efetivamente examinado:
Afirmações acrescentadas:
Afirmações enfraquecidas ou corrigidas:
Resultados negativos e limites:
Próxima pergunta discriminante:
```

### 22.3 Quando parar de coletar

Interromper uma rodada quando a decisão já está suficientemente sustentada, quando os novos resultados apenas repetem a mesma origem, ou quando a evidência necessária não está disponível no escopo autorizado. Encerrar a rodada não encerra o caso para sempre: definir o gatilho que justifica reabertura.

Uma investigação não deve ser premiada por permanecer indefinidamente aberta. O resultado “não é possível distinguir os operadores com a evidência pública examinada” pode evitar uma atribuição errada e liberar capacidade para uma pergunta mais útil.

### 22.4 Prevenir circularidade

Catálogos recentes podem reproduzir relatórios de fornecedores, outros catálogos ou texto derivado de análises anteriores. Usá-los para localizar uma fonte é diferente de tratá-los como corroborador independente. Antes de citar um novo site como confirmação, identificar de onde veio a observação.

Nesta rodada, resultados de agregadores foram usados somente como pistas de descoberta; as novas afirmações factuais se apoiam nas publicações originais listadas no capítulo 24. Não é atribuída independência a uma fonte simplesmente porque ela tem outro domínio ou outro idioma.

<a id="m23"></a>
## 23. Entregas práticas e critérios de aceitação

### 23.1 Três pacotes derivados prioritários

| Pacote | Casos | Entrega | Aceitação |
|---|---|---|---|
| Fraude financeira transfronteiriça | 001, 008, 012, 018 | Matriz família–distribuidor–campanha–país | Nenhuma equivalência sem fonte |
| Economia de serviços criminosos | 007, 013, 019 | Mapa de funções e relações documentadas | Anúncio, venda e uso em campos separados |
| Espionagem longitudinal | 004, 016, 017 | Linha temporal de evidência e atribuição | Silêncio editorial não vira inatividade |

Esses são produtos propostos para derivação do caderno, não arquivos já produzidos nesta rodada. Não dependem de contato com atores, compra de dados ou teste de infraestrutura de terceiros.

### 23.2 Critérios para promover uma ficha

Uma ficha sai de “pista” para “documentada” quando contém uma proposição delimitada, fonte original examinada, período conhecido ou explicitamente ausente e distinção entre fato e inferência. Para se tornar “operacionalmente útil”, precisa ainda indicar consumidor, decisão e evidência necessária no ambiente acompanhado.

Uma ficha pode ser documentalmente forte e não ter utilidade imediata para determinado setor. Isso não invalida a pesquisa; apenas impede priorização inadequada. Uma ameaça muito noticiada não deve substituir uma pergunta menos visível, mas relevante para a organização.

### 23.3 Atualização do plano de trabalho

1. Incorporar as novas relações sem fundir atores automaticamente.
2. Atualizar LATAM-012 com a separação explícita entre continuidade de família e de operador.
3. Abrir LATAM-017, 018 e 019 com as perguntas desta edição.
4. Rever a matriz geográfica para registrar papel do país e janela.
5. Fazer uma leitura crítica da fonte que mais sustenta cada julgamento principal.
6. Produzir uma nota de decisão por pacote, antes de acrescentar mais nomes.

A etapa 1 foi atendida documentalmente neste caderno; as demais tarefas operacionais devem registrar sua execução própria. Não há monitoramento automático implantado nem regras testadas em produção.

<a id="m24"></a>
## 24. Fontes da expansão e balanço de revisão

| ID | Fonte original | Uso e limite |
|---|---|---|
| N12 | [IBM X-Force — Hive0148 observed targeting Mexico and Costa Rica](https://www.ibm.com/think/x-force/ibm-x-force-threat-analysis-hive0148-observed-targeting-mexico-costa-rica) | Campanhas de fevereiro–março de 2025; distinção entre distribuidores e família |
| N13 | [Acronis — Grandoreiro goes north, 19/08/2026](https://www.acronis.com/en/tru/posts/grandoreiro-goes-north-from-brazil-to-mexico-with-a-new-dll-sideloading-campaign/) | Campanha de maio e telemetria de junho; vetor inicial com incerteza |
| N14 | [Forcepoint — Grandoreiro phishing campaigns](https://www.forcepoint.com/blog/x-labs/grandoreiro-trojan-targets-mexico-argentina-spain) | Alvos de campanha; atualização editorial de outubro de 2025 separada da observação |
| N15 | [Kaspersky — Careto is back, 12/12/2024](https://securelist.com/careto-is-back/114942/) | Atribuição média a alta do fornecedor; geografia de 2024 não inferida |
| N16 | [Kaspersky — Evolution of Zanubis](https://securelist.com/evolution-of-zanubis-banking-trojan-for-android/116588/) | Evolução até amostras de janeiro de 2025; operação peruana como hipótese do fornecedor |
| N17 | [Fiscalía do Equador — Operación Kaerb, 19/09/2024](https://www.fiscalia.gob.ec/operacion-kaerb-red-criminal-internacional-dedicada-a-delitos-ciberneticos-es-desarticulada-con-la-participacion-de-fiscalias-y-policias-de-6-paises/) | Fonte institucional sobre investigação e cooperação; não sentença de todos os participantes |
| N18 | [MPF argentino — cinco condenações em Kaerb, 12/11/2025](https://www.fiscales.gob.ar/ciberdelincuencia/operacion-kaerb-cinco-condenas-por-una-plataforma-para-cibercriminales-que-ensenaba-metodos-de-phishing-para-desbloquear-iphones/) | Desfecho do processo descrito; não extrapolado para outras jurisdições |

**Executado nesta rodada:** leitura das fontes acima nos recortes utilizados; atualização documental de Grandoreiro; três novas fichas; aprofundamento geográfico; protocolo de avaliação de intervenções; regras para evidência negativa e circularidade; integração ao caderno principal.

**Não executado:** verificação da situação atual de serviços criminosos; atribuição independente de pessoas; análise própria de amostras; coleta ativa em infraestrutura; revisão integral das referências antigas; implantação de regras; alterações no GitHub. As datas antigas dos anexos continuam válidas como datas históricas, sem atualização automática.


---

<a id="anexo-dossie"></a>
# Parte II — Dossiê histórico integral de 10/11/2026

**Referência preservada. As atualizações da Parte I prevalecem sobre pendências superadas. Os números B1–B22 correspondem às seções 1–22 da edição anterior.**


**Pesquisa documental · ampliada em 10 de novembro de 2026 · versão 2.0**

**Escopo:** atores com vínculo brasileiro, campanhas contra a América Latina, economia criminal e agenda de investigação. As seções 1–12 preservam a auditoria do snapshot APT4ALL e a pesquisa de 30/10/2026; as seções 13–22 acrescentam a análise regional. O repositório não foi recontado nesta ampliação. Fontes históricas são identificadas por período, sem presunção de atividade atual.

**Roteiro de leitura:** avaliação e inventário (1–2); fichas brasileiras e relações (3–6); cronologia e coleta (7–10); referências e limitações da base (11–12); apreciação regional (13–16); investigação, detecção e planejamento (17–21); fontes adicionais e limites (22).

**Objetivo:** estabelecer uma base documental para investigações OSINT/CTI, distinguindo atores, operadores, campanhas e famílias de malware. Este é um dossiê de fontes abertas, não uma atribuição judicial nem um inventário exaustivo de toda a criminalidade brasileira.

## B1. Avaliação executiva

O Brasil possui um ecossistema documentado de crime financeiro digital, distribuição de malware, venda de acesso, extorsão e hacktivismo. A documentação consultada não sustenta tratar esse conjunto como uma única organização ou como um programa estatal brasileiro.

Para iniciar investigações, priorizo **PLUMP SPIDER/BREEZE COMET, Exilware/BraZetsu, SAMBA SPIDER e Malteiro, ODYSSEY SPIDER/TA558, Prilex e operadores de Grandoreiro**. Essa seleção é um julgamento analítico: combina força documental, relevância operacional e possibilidade de formular perguntas verificáveis. Não constitui um ranking quantitativo de periculosidade.

Há quatro níveis diferentes de vínculo:

| Nível | Significado | Exemplos e limites |
|---|---|---|
| A — atribuição explícita | Fonte de pesquisa identifica base brasileira; ou operação policial estabelece presença de operadores no Brasil | PLUMP SPIDER, ODYSSEY SPIDER, SAMBA SPIDER, Exilware, Prilex; operadores de uma operação Grandoreiro |
| B — vínculo provável | A fonte usa linguagem de probabilidade ou fornece indícios ainda incompletos | Malteiro, UNC5176, operadores de SambaSpy/Sorillus; Poseidon tem indícios linguísticos, mas fonte rejeita atribuição conclusiva |
| C — foco brasileiro | Vitimologia ou operação no país; não prova origem/nacionalidade | PINEAPPLE, Water Saci, operadores de Coyote e PixPirate |
| D — alegação não corroborada | Catálogo, autodeclaração ou referência insuficiente | N4ughtysecTU e quatro registros históricos de hacktivismo do Atlas |

**Atribuição publicada não significa nacionalidade civil comprovada.** “Brazil-based” pode descrever localização operacional. Confiança na identificação de um malware não é confiança na localização de seus autores. Datas de relatórios não equivalem a datas de último ataque.

## B2. O que foi efetivamente lido no APT4ALL

Referência congelada: commit [`a87ca1fed26234841d14265a563aba767da8e44d`](https://github.com/Ridd1kulusC0d3r/apt4all/tree/a87ca1fed26234841d14265a563aba767da8e44d).

Foram examinados a árvore do repositório, `README.md`, `FONTES.md` e a base completa `docs/atlas/atores.json`. Não foi feita auditoria integral do código ou de todos os relatórios externos ligados ao repositório.

O JSON informa geração em **13/10/2026**, contém **1.355 atores** e traz **11 registros com `pais=BR`**. Cinco desses 11 não têm links nas fichas. Os números descrevem esse snapshot, não o universo real de atores brasileiros.

### B2.1 Todos os 11 registros marcados como Brasil

| Registro / ID | Origem do registro no Atlas | Resultado da revisão |
|---|---|---|
| Demonsad / `demonsad` | EternalLiberty; alias ATK127; sem links | Manter como pista não corroborada; não reproduzir “High” como confiança própria |
| Exilware / `exilware` | MISP; Group-IB | Atribuição brasileira explícita localizada; motivação financeira/IAB é mais adequada que o campo “espionagem” do Atlas |
| N4ughtysecTU / `n4ughtysectu` | MISP; imprensa | Brasil aparece como alegação dos próprios atacantes; rebaixar a atribuição geográfica |
| Newsec Group / `newsec-group` | EternalLiberty; ATK137; sem links | Pista não corroborada |
| Poseidon Group / `poseidon-group` | ATT&CK, MISP, EternalLiberty | Pesquisa original confirma português brasileiro, mas evita atribuição conclusiva |
| Pryzraky Group / `pryzraky-group` | EternalLiberty; ATK142; sem links | Pista não corroborada |
| SHADOW-WATER-063 / `shadow-water-063` | MISP; Trend Micro | Referência original localizada, mas corpo do artigo não foi recuperado; validação técnica pendente |
| Sprek3rsSec / `sprek3rssec` | EternalLiberty; ATK136; sem links | Pista não corroborada |
| TeamXRat / `teamxrat` | EternalLiberty, MISP; Kaspersky | Atribuição brasileira publicada; evidência histórica de 2016 |
| theMx0nday / `themx0nday` | Planilha; sem links | Fonte primária Wordfence localizada; ataque documentado em 2022 |
| Water Saci / `water-saci` | MISP; Trend Micro | Campanha brasileira bem documentada; separar alvo, local de operação e origem dos responsáveis |

### B2.2 Registros relevantes que o filtro Brasil perde

| Registro no snapshot | Problema | Tratamento recomendado |
|---|---|---|
| `malteiro`, alias Samba Spider | `pais=null`, embora a descrição diga “likely based in Brazil” | Registrar país provável e evidência; preservar incerteza |
| `sambaspider` | Ficha separada, ligada a Mispadu | Revisar possível duplicação com Samba Spider; não fazer merge sem procedência |
| `ta558`, alias Odyssey Spider | País ausente; aliases incluem Loda e CapturaTela | Acrescentar atribuição CrowdStrike e separar nomes de ferramentas de aliases de ator |
| `ta2725`, alias Plump Spider | Equivalência sem suporte primário localizado nesta revisão | Tratar a associação como disputada/não validada; manter TA2725 e PLUMP separados para análise |
| `poseidon` e `poseidon-group` | Duas fichas apontam ao mesmo relatório Kaspersky de 2016 | Forte candidato a duplicação editorial, sujeito a validação |
| `lapsus` | País ausente | Preservar caráter transnacional; registrar vínculo brasileiro separadamente |
| `usdod` | País ausente; referências anteriores à prisão noticiada em 2024 | Atualizar cronologia com distinção entre alegação, identificação jornalística e investigação policial |

A revisão também identificou nomes sem ficha nominal no conjunto de nomes/aliases examinado, como Prilex, ROBOT SPIDER, UNC5176, PINEAPPLE, BREEZE COMET, SLIM SPIDER e várias famílias bancárias. Isso não significa ausência de qualquer menção em todos os arquivos do repositório.

## B3. Fichas de atores e operações prioritárias

### B3.1 PLUMP SPIDER e BREEZE COMET — prioridade P1

**Natureza:** crime financeiro direcionado. **Vínculo:** PLUMP é explicitamente localizado no Brasil pela CrowdStrike; atividade desde pelo menos setembro de 2023. BREEZE COMET é o nome atual de UNC5669 no GTIG. A Mandiant descreve sobreposição com PLUMP SPIDER e SHADOW-AETHER-064, não uma identidade civil comprovada. [S01–S02]

**Comportamento documentado:** intrusões em organizações ligadas a pagamentos, acesso remoto sob pretexto de suporte e abuso de credenciais. O relatório de setembro de 2026 destaca exposição de segredos de aplicações, certificados mTLS e acesso a sistemas transacionais. [S02]

**Hipótese investigativa:** a cadeia combina obtenção de acesso corporativo e conhecimento específico do processo financeiro. Investigar cada fase separadamente; não atribuir todo golpe Pix a esse cluster.

**Coleta útil:** relatórios públicos de incidentes; cronologia de ferramentas e famílias; correlação autorizada entre logs de identidade, acesso remoto, uso de certificados e transações. **Lacunas:** delimitação entre fornecedor de acesso, operador de intrusão e responsável pelo saque; duração e alcance de cada sobreposição. A presença de XWORM ou AnyDesk isoladamente não identifica o grupo.

### B3.2 Exilware / BraZetsu — prioridade P1

**Natureza:** persona/ator de venda de acesso inicial; BraZetsu é o framework, não um alias humano. **Vínculo:** Group-IB atribui explicitamente o ator ao Brasil e a relação com BraZetsu com alta confiança. Publicação: 31/08/2026; evolução acompanhada desde fevereiro de 2026. [S03]

**Foco observado:** transformar sistemas comprometidos em acessos comercializáveis. A pesquisa descreve reconhecimento de ambientes empresariais, arquivos financeiros CNAB, certificados e plataformas de gestão. O Atlas classifica o motivo como espionagem, mas a finalidade comercial descrita recomenda **financeiro / initial access broker**. [S03]

**Hipótese investigativa:** campanhas posteriores podem pertencer a clientes diferentes do mesmo vendedor. Buscar relações “vende acesso a” e “distribui”, sem assumir um comando único.

**Coleta útil:** indicadores e versões publicados pelo pesquisador, padrões de configuração, cronologia de domínios em fontes passivas. **Lacunas:** escala real de vendas, número de clientes e fronteiras do ator. Não transformar coincidência de infraestrutura compartilhada em identidade operacional.

### B3.3 SAMBA SPIDER e Malteiro — prioridade P1

**Natureza:** operação/distribuição de Mispadu, também denominado URSA nas fontes consultadas. CrowdStrike descreve SAMBA SPIDER como indivíduo baseado no Brasil; MITRE caracteriza Malteiro como grupo provavelmente baseado no Brasil, ativo desde novembro de 2019. [S04–S06]

**Alvos:** América Latina e Europa, com destaque documental para México, Espanha e Portugal. **TTPs:** phishing, scripts em cadeia, carregadores e roubo de credenciais. SCILabs descreve comercialização de ferramentas e operação em modelo MaaS. [S05–S06]

**Questão de atribuição:** o Atlas relaciona Malteiro a Samba Spider, mas as unidades analíticas dos fornecedores diferem. Preservar os dois rótulos, a fonte da equivalência e seu escopo. Mispadu=URSA no nível de família não demonstra UNC5176=SAMBA SPIDER=Malteiro em toda campanha.

**Coleta útil:** configurações, versões, scripts e janelas temporais documentadas; rastrear separadamente criador, distribuidor e operador. **Lacunas:** multiplicidade de clientes e papel de intermediários. A primeira tarefa é resolver `malteiro` versus `sambaspider` sem perder proveniência.

### B3.4 UNC5176 — prioridade P2

**Vínculo:** suspeito de operar a partir do Brasil, segundo Google/Mandiant em 2024. Distribui URSA e tem histórico de alvos latino-americanos e espanhóis. [S07]

**Fato versus hipótese:** o uso da mesma família atribuída a outros clusters justifica comparação, não fusão. Esta ficha deve continuar independente até existir declaração explícita de equivalência ou evidência técnica suficientemente discriminante.

**Pergunta:** é um distribuidor, um conjunto de clientes, ou uma visão parcial de outra operação? **Próximo passo:** construir uma matriz de campanhas com período, remetentes, carregadores, configuração e referência; testar diferenças, além de procurar semelhanças. Evidência encontrada não sustenta declarar atividade corrente em outubro de 2026.

### B3.5 ODYSSEY SPIDER / TA558 — prioridade P1

**Vínculo:** CrowdStrike identifica base no Brasil e apresenta TA558 como identificador comunitário. Proofpoint acompanha TA558 desde 2018. [S08–S09]

**Alvos e método:** hotelaria, turismo e negócios relacionados; mensagens sobre reservas, anexos ou links e uso de vários RATs. A cadeia de distribuição mudou ao longo do tempo. [S09]

**Separação importante:** Loda e Revenge RAT são ferramentas utilizadas; não devem se tornar automaticamente nomes do grupo. Kaspersky publicou em 2025 associação entre RevengeHotels e TA558, com cronologia própria; registrar o fornecedor dessa relação antes de unificar históricos. [S10]

**Hipótese:** o acesso a fluxos de reserva e atendimento facilita fraude contra clientes. **Coleta útil:** temas e metadados de e-mail, domínios históricos, artefatos de documentos e contexto de comprometimento. **Lacuna:** distinguir a infraestrutura própria de sites de hotéis comprometidos; um domínio de vítima não implica conivência de seu proprietário.

### B3.6 ROBOT SPIDER / CryptersAndTools / Fsociety — prioridade P2

**Natureza:** fornecedor de crypter como serviço. A ficha CrowdStrike o associa ao Brasil e acompanha desenvolvimento desde pelo menos fevereiro de 2017. CryptersAndTools e Fsociety aparecem como identificadores comunitários. [S11]

**Importância:** um prestador pode conectar operações diferentes por tecnologia, sem compartilhar sua autoria ou objetivos. Trata-se de uma excelente linha de investigação do ecossistema de fornecedores.

**Hipótese:** semelhanças entre campanhas podem resultar da contratação do mesmo serviço. **Coleta útil:** documentação de versões e relações fornecedor–cliente publicadas; comparar funcionalidades comuns e componentes específicos. **Lacuna:** quais clientes foram confirmados pelo fornecedor de inteligência e em qual período. Não inferir nacionalidade dos clientes pela nacionalidade atribuída ao prestador.

### B3.7 Prilex — prioridade P1

**Natureza:** ator e nome de malware usados na literatura. Kaspersky o descreve explicitamente como brasileiro, com trajetória de ATM para PoS/TEF. A pesquisa de 2022 documenta atividade desde 2014, engenharia social de falso suporte e ferramentas especializadas em pagamentos. [S12]

**Evolução:** a atualização de janeiro de 2023 descreve bloqueio de transações por aproximação para induzir inserção de cartão. Isso é diferente de uma quebra universal da criptografia NFC. [S13]

**Hipótese:** proximidade com processos e suporte de pagamentos é uma vantagem operacional. **Coleta útil:** versões, fornecedores afetados, atendimento remoto, alterações de software e correlação com fraude em ambientes autorizados. **Lacunas:** divisão entre desenvolvedores e afiliados; continuidade contemporânea. O relatório alerta que anúncios atribuídos ao grupo podem ser imitações: não autenticar um vendedor por usar o nome Prilex.

### B3.8 Operadores de Grandoreiro — prioridade P1

**Natureza:** família de malware e operações associadas; não presumir um único grupo estável. **Vínculo forte:** INTERPOL documenta prisões no Brasil de cinco administradores/programadores/operadores de uma operação em janeiro de 2024. ESET explica sua participação técnica. [S14–S15]

**Alvos:** diferentes campanhas atingem Brasil, México, Espanha e Argentina, com mudanças de foco ao longo dos anos. A análise da ESET oferece indicadores históricos e descrição do DGA. [S15]

**Ponto temporal:** interrupção policial não significa erradicação de toda a família. O relatório financeiro da Kaspersky sobre 2025 relata continuidade. [S16]

**Coleta útil:** comparar configurações e campanhas anteriores/posteriores à operação; registrar qual infraestrutura pertence a cada período. **Lacunas:** sobrevivência de operadores, novos afiliados ou reutilização de código. Prisões são eventos processuais, não autorização para atribuir todas as campanhas posteriores às mesmas pessoas.

### B3.9 TeamXRat / CorporacaoXRat — prioridade histórica P3

**Vínculo:** pesquisa Kaspersky de 29/09/2016 descreve grupo brasileiro associado a Xpan e trajetória de ransomware. Ataques a empresas e hospital, uso de RDP exposto e credenciais fracas estão documentados. [S17]

**Investigação:** útil como estudo histórico da transição de crime bancário para extorsão. Comparar artefatos antigos e eventuais reaparições, sem reutilizar indicadores de 2016 como bloqueios atuais por padrão.

**Lacunas:** atividade atual, continuidade de membros e vínculos com marcas posteriores. A presença de português em uma nota de resgate contemporânea não demonstra TeamXRat.

### B3.10 theMx0nday / Monday Group — prioridade histórica P3

**Vínculo:** Wordfence identifica o ator como baseado no Brasil em pesquisa de 01/03/2022. A análise documenta ataques a universidades ucranianas e apoio declarado à Rússia. [S18]

**Correção de método:** o relatório distingue país do ator, sede do provedor e geolocalização de um servidor. Também esclarece que as estatísticas analisadas tratam de tentativas de exploração de WordPress, não de DDoS. Assim, a descrição de DDoS no Atlas exige fonte separada.

**Investigação:** reconstruir reivindicações públicas, datas de alterações e confirmação independente das vítimas. **Lacunas:** autenticidade e continuidade do pseudônimo, composição e atividade após 2022. Apoio político declarado não demonstra direção estatal russa.

### B3.11 SLIM SPIDER — prioridade de validação P2

**Natureza:** eCrime dirigido a instituições financeiras brasileiras desde pelo menos março de 2026, segundo ficha CrowdStrike; menciona MikeDor, Pix, ativos digitais e nuvem. A página associa Brasil geograficamente, mas o texto público é truncado. [S19]

**Decisão:** acompanhar como candidato com nexo brasileiro; não atribuir alta confiança nacional com base apenas na localização exibida no perfil.

**Pergunta:** há continuidade operacional ou sobreposição com PLUMP/BREEZE, ou somente vitimologia semelhante? **Lacunas:** origem detalhada, TTPs completos e indicadores públicos. Não completar esses campos por analogia com outros grupos financeiros.

## B4. Operações, famílias e vínculos que exigem tratamento separado

### B4.1 Poseidon Group — caso de atribuição excessiva no Atlas

A Kaspersky apresentou o caso em fevereiro de 2016: espionagem comercial e extorsão para contratação de serviços de segurança, com atividade desde pelo menos 2005. Encontrou português brasileiro no código e em comandos, mas declarou que não especulava sobre atribuição. [S20]

**Avaliação:** vínculo linguístico brasileiro bem documentado; localização/nacionalidade menos segura que `pais=BR` sugere. Não há fundamento nessa fonte para chamar Poseidon de APT estatal brasileiro. A atividade descrita como corrente era corrente em 2016, não necessariamente em 2026.

**Pergunta investigativa:** há campanhas posteriores com continuidade técnica e operacional verificável? Preservar também a hipótese de reutilização das ferramentas. Prioridade histórica P3.

### B4.2 PINEAPPLE e Astaroth/Guildma

Google descreve PINEAPPLE como distribuidor de Astaroth, com iscas fiscais brasileiras e abuso de serviços legítimos de nuvem. O relatório sustenta atividade contra brasileiros, mas não estabelece sozinho nacionalidade dos operadores. [S07]

CrowdStrike publicou em 29/07/2026 a adoção de spambot via WhatsApp Web pelos operadores de Astaroth, com relação de desenvolvimento a componentes associados a Vareg/Water Saci/Eternidade. [S21]

**Avaliação:** tratar PINEAPPLE como cluster de distribuição, Astaroth/Guildma como família e as relações de código como relações de código. **Investigação:** comparar versões de propagação e infraestrutura publicada, distinguindo fornecedor comum de controle comum. Prioridade P1 para estudo técnico, C para nacionalidade não estabelecida nesta pesquisa.

### B4.3 Water Saci / SORVEPOTEL

A pesquisa Trend Micro de 02/12/2025 documenta propagação pelo WhatsApp, múltiplos formatos de arquivo e mudança de scripts. O uso de IA aparece como avaliação dos pesquisadores, não prova de autonomia total. [S22]

**Avaliação:** operação com forte foco brasileiro; o país de vítimas não basta para localizar seus responsáveis. SORVEPOTEL, rotinas de propagação, payload bancário e ator precisam ser entidades distintas.

**Investigação:** reconstruir o que cada estágio faz e qual fonte nomeia cada componente; testar separadamente a relação com Astaroth. Prioridade P1 técnica, origem pendente.

### B4.4 SHADOW-WATER-063 / Banana RAT

O Atlas aponta uma publicação Trend Micro de maio de 2026 e descreve associação com Banana RAT. A URL original retornou a estrutura do site, sem o corpo da pesquisa. A existência do título também apareceu no índice do próprio fornecedor. [S23]

**Avaliação:** pista relevante de fraude bancária brasileira; conteúdo técnico e confiança geográfica não foram validados diretamente nesta coleta. Por isso, não reproduzo listas de técnicas e indicadores de agregadores como se tivessem sido verificadas na origem.

**Próximo passo:** recuperar uma versão oficial legível ou cópia arquivada íntegra; conferir a expressão exata da atribuição. Prioridade P2 de aquisição documental.

### B4.5 TA2725

Proofpoint o acompanha desde março de 2022. Pesquisas de 2023 e 2025 descrevem campanhas com malware bancário, incluindo Grandoreiro, Mispadu e Astaroth, além de ScreenConnect em campanhas de janeiro de 2025. [S24–S25]

**Avaliação:** cluster útil para investigar a distribuição de ameaças do ecossistema brasileiro. As fontes consultadas não bastam para ratificar o alias PLUMP SPIDER registrado no Atlas. Uso de múltiplos payloads reforça a necessidade de separar distribuição de autoria.

**Próximo passo:** obter declaração de equivalência do fornecedor responsável ou comparar campanhas delimitadas. Preservar a relação do Atlas como alegação de catálogo até resolução. Prioridade P2.

### B4.6 SambaSpy / Sorillus

Orange Cyberdefense publicou em 16/06/2025 uma investigação de campanhas europeias provavelmente provenientes de atores falantes de português brasileiro. A análise relaciona a campanha a Sorillus, também documentado como SambaSpy, e descreve uso de serviços de túnel. [S26]

**Avaliação:** vínculo provável, não nacionalidade provada; a ferramenta é comercializada e tem versões reutilizadas. Não confundir SambaSpy com SAMBA SPIDER por semelhança de nome.

**Coleta útil:** configurações, encadeamento de arquivos, janelas de atividade e padrões de distribuição publicados. **Lacuna:** identidade dos operadores de cada campanha. Prioridade P2.

### B4.7 Ecossistema bancário adicional

| Família / conjunto | O que a evidência sustenta | O que investigar sem presumir |
|---|---|---|
| Tétrade | Designação Kaspersky para Guildma, Javali, Melcoz e Grandoreiro; desenvolvimento ligado ao crime brasileiro [S27] | Não é prova de uma gangue única controlando quatro famílias |
| Javali / Ousaban | Javali integra a Tétrade; Ousaban integra a série ESET [S27–S28] | Validar a equivalência por fonte e versão antes de consolidar histórico |
| Melcoz / Mekotio | Melcoz na pesquisa Kaspersky e Mekotio na série ESET [S27–S28] | Preservar nomenclaturas do fornecedor; não deduzir operador único |
| Bizarro | Kaspersky atribui origem brasileira à família, com expansão internacional [S29] | Separar desenvolvedores, afiliados e redes de monetização |
| Ghimob | Kaspersky associa a operação Android a Guildma por infraestrutura e protocolo [S30] | Manter relação como avaliação técnica da fonte |
| Coyote | Trojan documentado em 2024 com forte foco em bancos brasileiros e cadeia Squirrel/Node.js/Nim [S31] | Foco e idioma não resolvem autoria nacional |
| BRATA | RAT Android apresentado como brasileiro em 2019 [S32] | Não presumir que operadores atuais ou estrangeiros sejam os desenvolvedores originais |
| PixPirate | Cleafy documenta Android, abuso de acessibilidade e automação de transferências Pix [S33] | O nome e o alvo Pix não demonstram nacionalidade |
| Amavaldo, Casbaneiro, Vadokrist, Numando | Famílias detalhadas na série ESET de trojans latino-americanos [S28] | Separar parentesco de código, infraestrutura e autoria |
| Krachulka, Lokorrito, Zumanek | Pistas históricas na síntese ESET; algumas famílias estavam inativas no período do relatório [S28] | “Inativo em 2021” não resolve estado atual; exigir nova observação |

Essas linhas ampliam a cobertura técnica, mas **não acrescentam automaticamente um ator brasileiro para cada nome de malware**. A série ESET é especialmente útil para aprender características discriminantes entre famílias semelhantes.

## B5. Extorsão, personas e atribuições frágeis

### B5.1 LAPSUS$ / DEV-0537 / Strawberry Tempest

Microsoft documenta extorsão, roubo de dados, engenharia social e ataques centrados em identidade; o nome DEV-0537 foi atualizado para Strawberry Tempest. [S34]

O vínculo brasileiro inclui investigações noticiadas em 2022, mas a organização é descrita como transnacional. Esta coleta consultou cobertura jornalística da Operação Dark Cloud; não obteve sentença que permita tratar alegações processuais como condenação. [S35]

**Investigação:** priorizar a cronologia dos incidentes e os comunicados das vítimas. Não classificar automaticamente Scattered Spider, LAPSUS$ e marcas de alianças posteriores como o mesmo grupo. A relação entre pessoas e marcas muda com o tempo.

### B5.2 USDoD

A persona existe no Atlas sem país. CrowdStrike publicou resposta às alegações de divulgação de sua lista de atores. A prisão de suspeito no Brasil em outubro de 2024 foi noticiada por Krebs e pela Agência Brasil, reproduzida por O Povo. [S36–S38]

**Limite:** a página original da PF redirecionou para conteúdo restrito; a relação entre a operação policial e o pseudônimo foi consultada na cobertura jornalística. Não afirmo decisão judicial final nem continuidade da persona depois da prisão.

**Investigação:** distinguir informação obtida por intrusão, por credenciais de terceiros ou por acesso a conteúdo já disponibilizado a clientes. Reivindicação de “breach” não comprova comprometimento da infraestrutura alegada. Não é necessário reunir dados pessoais do suspeito para analisar esses comportamentos.

### B5.3 N4ughtysecTU

O Atlas afirma Brasil, mas a cobertura do incidente TransUnion de 2022 registra que o próprio grupo **alegava** estar no Brasil. A confirmação do incidente pela empresa não valida essa origem nem todos os volumes anunciados pelos criminosos. [S39]

**Decisão:** origem não confirmada; investigar como operação de extorsão com alegação de vínculo brasileiro. Manter separadas as tabelas “declarações do atacante” e “confirmações da vítima”.

### B5.4 Demonsad, Newsec Group, Pryzraky Group e Sprek3rsSec

As quatro fichas contêm país e confiança, mas não fontes individuais ou descrição operacional. Buscas por nomes e aliases trouxeram principalmente catálogos, sem pesquisa primária suficiente para um perfil substantivo.

**Decisão:** preservar os quatro nomes como fila de validação. Não inventar membros, campanhas, capacidades ou status atual. Uma segunda página que copia a mesma tabela não é confirmação independente. Cada nome só deve subir de prioridade quando houver evidência contextualizada: publicação original, incidente confirmado, autoria da atribuição e data.

## B6. Relações que podem e não podem ser usadas

| Relação | Estado nesta revisão | Como representar |
|---|---|---|
| UNC5669 → BREEZE COMET | Renomeação explícita GTIG [S02] | `renamed-to` |
| BREEZE COMET ↔ PLUMP SPIDER / SHADOW-AETHER-064 | Sobreposição explícita; CrowdStrike lista identificadores comunitários [S01–S02] | `overlaps-with`, com fonte e período |
| ODYSSEY SPIDER ↔ TA558 | Identificador comunitário explícito [S08] | `alias-of`, com escopo do fornecedor |
| Malteiro → Mispadu/URSA | Operação documentada [S05–S06] | `operates` |
| SAMBA SPIDER → Mispadu | Operação documentada [S04] | `operates` |
| UNC5176 → URSA | Distribuição documentada [S07] | `distributes` |
| Exilware → BraZetsu → marketplace | Relação atribuída pela Group-IB [S03] | Ator, malware e serviço em nós distintos |
| PINEAPPLE → Astaroth | Distribuição documentada [S07] | `distributes` |
| Astaroth spambot ↔ componentes Water Saci/Vareg | Relação de desenvolvimento descrita [S21] | `shares-code-with`, não identidade de ator |
| TA2725 ↔ PLUMP SPIDER | Presente no Atlas, não confirmado nas fontes primárias lidas | `unverified-alias` |
| Poseidon ↔ Poseidon Group | Mesma referência de 2016 nas duas fichas | Candidato a deduplicação editorial |
| Loda ↔ TA558 | Ferramenta usada, não identidade demonstrada [S09] | `uses`, não `alias-of` |
| SambaSpy ↔ SAMBA SPIDER | Não estabelecida | Não criar relação por semelhança lexical |

**Exclusões importantes:** SQUAB SPIDER/FIN13, Blind Eagle e Dark Caracal não se tornam brasileiros por atacar a região. As fontes consultadas descrevem SQUAB como focado em LATAM sem fixar Brasil como origem; MITRE atribui Dark Caracal a vínculo libanês. [S40–S41]

## B7. Cronologia documental essencial

| Data / período | Evento ou publicação | Interpretação |
|---|---|---|
| 2005 ou antes | Início atribuído às operações Poseidon no estudo de 2016 | Observação retrospectiva, não descoberta contemporânea |
| 2014 | Início de Prilex segundo Kaspersky | Contexto histórico |
| 2016 | Publicações Poseidon e TeamXRat | Evidência histórica, não estado atual |
| 2018 | Início do acompanhamento TA558 pela Proofpoint | Limite de visibilidade do fornecedor |
| 2019 | Malteiro/Mispadu e BRATA nas fontes | Atores e famílias diferentes |
| 2020 | Tétrade e Ghimob | Internacionalização e expansão mobile documentadas |
| 2022 | theMx0nday; investigação Dark Cloud; estudo Prilex | Separar os três contextos |
| Janeiro de 2024 | Operação contra administradores de Grandoreiro | Interrupção parcial, sem presumir erradicação |
| 2024 | UNC5176/PINEAPPLE no relatório Google; descoberta Coyote | Origem e vitimologia não são intercambiáveis |
| Junho de 2025 | Orange Cyberdefense: Sorillus na Europa | Vínculo lusófono provável |
| Dezembro de 2025 | Trend Micro: evolução Water Saci | Propagação e possível assistência de IA |
| Maio de 2026 | Publicação referenciada sobre Banana RAT | Corpo primário ainda pendente nesta coleta |
| 29/07/2026 | CrowdStrike: spambot de Astaroth | Atualização técnica com ligação de código |
| 31/08/2026 | Group-IB: Exilware/BraZetsu | IAB e reconhecimento de valor empresarial |
| 01/09/2026 | GTIG: BREEZE COMET | Atualização importante para pagamentos corporativos |
| 13/10/2026 | Data de geração declarada pelo Atlas | Data de integração, não atualização de cada evidência |

## B8. Plano de investigação OSINT/CTI

As ações a seguir são propostas analíticas; não foram executadas contra infraestrutura de atacantes ou vítimas nesta pesquisa.

### B8.1 Perguntas prioritárias de inteligência

| ID | Pergunta | Evidência que ajudaria a responder |
|---|---|---|
| PIR-01 | Quais operações têm atribuição de base brasileira realmente sustentada? | Declaração original, metodologia, evidências independentes e data |
| PIR-02 | Quem desenvolve, distribui, vende acesso e monetiza? | Relações documentadas entre serviços, campanhas e configurações |
| PIR-03 | Quais campanhas são atuais? | Observações datadas de 2026, não simples republicações |
| PIR-04 | Há convergência entre fraude no endpoint e comprometimento de sistemas financeiros corporativos? | Incidentes com cadeia completa e papéis discriminados |
| PIR-05 | Quais aliases do Atlas estão errados ou amplos demais? | Declarações de equivalência dos fornecedores e contraexemplos |
| PIR-06 | Quais artefatos permitem detecção sem depender da nacionalidade? | Sequências comportamentais e testes com telemetria autorizada |

### B8.2 Ordem de trabalho sugerida

1. **Normalizar o catálogo.** Criar uma entidade por ator, malware, campanha e serviço. Marcar relações não verificadas. Guardar o snapshot do Atlas como ponto de comparação.
2. **Abrir quatro casos iniciais.** Pagamentos corporativos (PLUMP/BREEZE), IAB (Exilware), distribuição bancária (SAMBA/Malteiro/UNC5176) e hotelaria (TA558).
3. **Criar linhas do tempo independentes.** Registrar data da publicação, data do evento e janela de observação em colunas diferentes.
4. **Coletar fontes passivas.** Publicações dos pesquisadores, metadados públicos de amostras, histórico DNS/certificados e arquivos públicos de páginas, quando disponíveis e permitidos. Nunca visitar diretamente um C2 só porque consta de um relatório.
5. **Testar hipóteses alternativas.** Mesmo código pode vir de fornecedor comum; mesmo domínio pode ser serviço compartilhado; mesma vítima pode ter mais de um intruso.
6. **Gerar produto defensivo.** Para cada caso, produzir uma ficha de ator, grafo de relações, matriz de evidências, hipóteses de hunting e lista de lacunas.

### B8.3 Critério para promover uma pista

Uma pista passa a achado quando existe fonte identificável, contexto temporal e sustentação específica. Duas fontes só contam como independentes se não derivarem da mesma publicação. Um indicador só vira relação entre atores quando houver motivo para descartar compartilhamento de hospedagem, revenda de acesso ou reutilização de código.

**Confiança alta:** múltiplos elementos independentes convergem e não há alternativa forte. **Moderada:** fonte competente com evidência parcial, ou convergência ainda incompleta. **Baixa:** autodeclaração, inferência linguística isolada ou catálogo sem origem rastreável. Esses rótulos são avaliações deste dossiê; confiança declarada pelo fornecedor deve ficar em outro campo.

### B8.4 Modelo de registro de evidência

| Campo | Conteúdo exigido |
|---|---|
| `evidence_id` | Identificador único e estável |
| `claim` | Uma afirmação verificável; evitar misturar origem, atividade e identidade |
| `entity_type` | Ator, campanha, malware, serviço, infraestrutura ou vítima |
| `source_url` / `publisher` | URL original e organização responsável |
| `published_at` / `observed_at` / `retrieved_at` | Publicação, período do fato e coleta |
| `source_claim_confidence` | Confiança textual do fornecedor, sem inventar percentual |
| `analyst_confidence` | Avaliação e justificativa próprias |
| `relation_type` | Usa, distribui, sobrepõe, renomeia, compartilha código etc. |
| `alternative_explanations` | Explicações concorrentes consideradas |
| `limitations` | Trecho truncado, fonte secundária, arquivo indisponível, viés de telemetria |
| `artifact_hash` | Hash apenas quando uma cópia foi realmente preservada |
| `review_status` | Pendente, corroborado, contradito, histórico ou revogado |

### B8.5 Consultas para aprofundamento

Usar variantes exatas, restrições de domínio e janelas temporais. Exemplos de consultas, não resultados adicionais já verificados:

```text
"BREEZE COMET" OR "UNC5669" OR "SHADOW-AETHER-064"
"PLUMP SPIDER" "CL-CRI-1163"
"TA2725" "PLUMP" site:proofpoint.com
"Malteiro" "Mispadu" site:blog.scilabs.mx
"SAMBA SPIDER" site:crowdstrike.com
"UNC5176" site:cloud.google.com
"Exilware" "BraZetsu" site:group-ib.com
"TA558" "RevengeHotels" site:securelist.com
"theMx0nday" site:wordfence.com
"Banana RAT" "SHADOW-WATER-063" site:trendaisecurity.com
"Demonsad" "ATK127"
"Newsec Group" "ATK137"
"Sprek3rsSec" "ATK136"
"Pryzraky Group" "ATK142"
```

Pesquisar também datas e nomes dos autores dos relatórios; isso ajuda a reencontrar materiais migrados entre domínios. Marcas homônimas devem ser descartadas pela falta de contexto técnico, nunca associadas ao crime por coincidência nominal.

## B9. Hipóteses defensivas e telemetria

Estas são propostas de hunting, **não regras testadas nem atribuições automáticas**. A finalidade é reduzir o tempo entre sinal técnico e investigação contextual.

| Frente | Hipótese defensiva | Telemetria | Falso positivo / limite |
|---|---|---|---|
| PLUMP/BREEZE | Novo acesso remoto seguido de acesso incomum a segredos e operações financeiras | EDR, IdP, auditoria cloud, APIs e logs transacionais | Suporte legítimo; validar chamado e identidade |
| Exilware | Processo não autorizado combina descoberta de ERP e leitura de remessas/certificados | Processo, acesso a arquivos, inventário de aplicações | Sistemas de integração e backup também fazem isso |
| Mispadu/URSA | Arquivo recebido dispara cadeia de scripts, carregador e acesso a credenciais | E-mail, árvore de processos, AMSI e EDR | Administração legítima; exigir contexto de entrega |
| TA558 | Isca de reserva em caixa operacional seguida de execução de payload | Gateway de e-mail, endpoint e logs de contas de reservas | Documentos reais de fornecedores |
| Prilex | Sessão de suporte não reconhecida coincide com alteração de TEF e anomalia de pagamento | Suporte remoto, integridade de software, registros de TEF | Manutenção autorizada e falhas de rede |
| Water Saci/Astaroth | Automação incomum de navegador após recebimento de arquivo em mensageria | EDR e logs locais de navegador, respeitando escopo autorizado | Automação legítima de atendimento |
| Mobile | Novo serviço de acessibilidade coincide com comportamento financeiro anômalo | Sinais de dispositivo e antifraude disponíveis ao titular/organização | Acessibilidade legítima; não bloquear usuários por necessidade assistiva |

Para ATT&CK, usar a técnica específica sustentada pelo evento, registrando versão da matriz e fonte. O perfil Malteiro G1026 fornece um ponto inicial rastreável; copiar todas as técnicas de um software para todos os seus operadores produziria cobertura enganosa. [S05]

## B10. Melhorias concretas propostas para o APT4ALL

Nenhuma alteração foi publicada no repositório nesta entrega.

1. Separar `origin_assessment`, `operating_location`, `target_countries` e `language_evidence`.
2. Substituir confiança heterogênea (`High`, `50`, vazio) por campos distintos para confiança da fonte e confiança editorial, com justificativa.
3. Preservar origem de cada alias; usar relações tipadas para sobreposição e ferramentas.
4. Acrescentar data da evidência por afirmação. Atualização do JSON não deve rejuvenescer um relatório de 2016.
5. Criar fila de revisão para `ta2725 ↔ Plump Spider`, `malteiro ↔ sambaspider`, `poseidon ↔ poseidon-group` e aliases de software em TA558.
6. Revisar a motivação de Exilware e a atribuição geográfica de Poseidon/N4ughtysecTU.
7. Incluir os novos perfis com fontes próprias; não depender apenas do país importado de agregadores.
8. Exibir no Atlas os estados “atribuído”, “provável”, “autodeclarado”, “alvo no Brasil” e “evidência histórica”.

Estrutura documental sugerida: `dossies/brasil/README.md`, `atores/`, `campanhas/`, `evidencias.json`, `relacoes.json` e `lacunas.md`. Trata-se de proposta de organização, não de arquivos já criados no GitHub.

## B11. Bibliografia comentada e rastreabilidade

Todas as referências abaixo foram consultadas ou tiveram sua limitação de acesso explicitada em **30/10/2026**. Perfis dinâmicos refletem a consulta, não necessariamente uma publicação de 2026. A bibliografia prioriza produtores da pesquisa; notícias são usadas para eventos públicos e são identificadas como secundárias.

| ID | Fonte e link | Utilidade / ressalva |
|---|---|---|
| S01 | [CrowdStrike — PLUMP SPIDER](https://www.crowdstrike.com/en-us/adversaries/plump-spider/) | Atribuição de base brasileira; identificadores comunitários; ficha pública parcial |
| S02 | [GTIG/Mandiant — BREEZE COMET, 01/09/2026](https://cloud.google.com/blog/topics/threat-intelligence/financially-motivated-threat-actor-breeze-comet-targets-brazil) | Intrusões financeiras e sobreposição; contém recomendações e detecções |
| S03 | [Group-IB — BraZetsu, 31/08/2026](https://www.group-ib.com/blog/brazetsu-ai-enhanced-iab-marketplace/) | Exilware, IAB, versões e evidência de atribuição |
| S04 | [CrowdStrike — SAMBA SPIDER](https://www.crowdstrike.com/en-us/adversaries/samba-spider/) | Base brasileira e operação Mispadu |
| S05 | [MITRE ATT&CK — Malteiro G1026](https://attack.mitre.org/groups/G1026/) | País provável, técnicas e referências por comportamento |
| S06 | [SCILabs — Cyber Threat Profile Malteiro, 23/12/2021](https://blog.scilabs.mx/en/2021/12/23/cyber-threat-profile-malteiro/) | Pesquisa original de operador, distribuição e MaaS |
| S07 | [Google — Cyber threats targeting Brazil, 2024](https://cloud.google.com/blog/topics/threat-intelligence/cyber-threats-targeting-brazil/) | UNC5176, PINEAPPLE e distinção entre alvo brasileiro e origem |
| S08 | [CrowdStrike — ODYSSEY SPIDER](https://www.crowdstrike.com/en-us/adversaries/odyssey-spider/) | Base brasileira e relação explícita com TA558 |
| S09 | [Proofpoint — Reservations Requested: TA558, 2022](https://www.proofpoint.com/us/blog/threat-insight/reservations-requested-ta558-targets-hospitality-and-travel) | Cronologia, campanhas, indicadores históricos e padrões de reservas |
| S10 | [Kaspersky — Return of RevengeHotels, 2025](https://windows.kaspersky.com/about/press-releases/kaspersky-discovers-the-return-of-revengehotels-leveraging-ai-in-attacks-on-brazilian-hotels) | Atualização e associação a TA558; comunicado do produtor da pesquisa |
| S11 | [CrowdStrike — ROBOT SPIDER](https://www.crowdstrike.com/en-us/adversaries/robot-spider/) | Prestador de crypter e identificadores; ficha parcial |
| S12 | [Securelist — Prilex evolution, 2022](https://securelist.com/prilex-atm-pos-malware-evolution/107551/) | Ator brasileiro, evolução e ressalvas sobre imitações |
| S13 | [Securelist — Prilex and contactless, 31/01/2023](https://securelist.com/prilex-modification-now-targeting-contactless-credit-card-transactions/108569/) | Atualização PoS/NFC e limites da interpretação |
| S14 | [INTERPOL — Grandoreiro disruption, 18/03/2024](https://www.interpol.int/News-and-Events/News/2024/Disrupting-a-Grandoreiro-malware-operation) | Fonte institucional sobre operação e prisões |
| S15 | [ESET — Grandoreiro disruption, 30/01/2024](https://www.welivesecurity.com/en/eset-research/eset-takes-part-global-operation-disrupt-grandoreiro-banking-trojan/) | Análise técnica e indicadores com data |
| S16 | [Securelist — Financial threat report 2025](https://securelist.com/financial-threat-report-2025/119304/) | Continuidade de Grandoreiro após interrupção; viés de telemetria do fornecedor |
| S17 | [Securelist — TeamXRat, 29/09/2016](https://securelist.com/teamxrat-brazilian-cybercrime-meets-ransomware/76153/) | Ransomware brasileiro histórico |
| S18 | [Wordfence — Ukraine universities, 01/03/2022](https://www.wordfence.com/blog/2022/03/ukraine-universities-hacked-by-brazilian-via-finland-as-russian-invasion-started/) | theMx0nday; correção sobre localização do provedor |
| S19 | [CrowdStrike — SLIM SPIDER](https://www.crowdstrike.com/en-us/adversaries/slim-spider/) | Pista de 2026; conteúdo público truncado |
| S20 | [Securelist — Poseidon Group, 2016](https://securelist.com/poseidon-group-a-targeted-attack-boutique-specializing-in-global-cyber-espionage/73673/) | Essencial para não exagerar a atribuição brasileira |
| S21 | [CrowdStrike — Astaroth spambot, 29/07/2026](https://www.crowdstrike.com/en-us/blog/inside-astaroths-new-spambot-component/) | Propagação, relação de código e regra YARA publicada |
| S22 | [Trend Micro/TrendAI — Water Saci, 02/12/2025](https://www.trendaisecurity.com/en-us/resources-insights/trendai-security-blog/water-saci) | Evolução técnica; IA como avaliação, não certeza irrestrita |
| S23 | [Trend Micro — Banana RAT](https://www.trendmicro.com/en_us/research/26/e/banana-rat.html) | URL do Atlas; corpo não recuperado nesta coleta |
| S24 | [Proofpoint — Copacabana to Barcelona, 23/10/2023](https://www.proofpoint.com/au/blog/threat-insight/copacabana-barcelona-cross-continental-threat-brazilian-banking-malware) | TA2725 e expansão de campanhas |
| S25 | [Proofpoint — RMM tooling, 2025](https://www.proofpoint.com/us/blog/threat-insight/remote-monitoring-and-management-rmm-tooling-increasingly-attackers-first-choice) | Atualização TA2725/ScreenConnect |
| S26 | [Orange Cyberdefense — SambaSpy to Sorillus, 16/06/2025](https://www.orangecyberdefense.com/za/blog/cert-news/from-sambaspy-to-sorillus-dancing-through-a-multi-language-phishing-campaign-in-europe) | Vínculo lusófono provável; análise com corte em 03/06/2025 |
| S27 | [Securelist — The Tétrade, 14/07/2020](https://securelist.com/the-tetrade-brazilian-banking-malware/97779/) | Quatro famílias, internacionalização e limites de atribuição |
| S28 | [ESET — The dirty dozen, 15/12/2021](https://www.welivesecurity.com/2021/12/15/dirty-dozen-latin-america-amavaldo-zumanek/) | Porta de entrada para a série de 12 famílias |
| S29 | [Kaspersky — Bizarro, 17/05/2021](https://www.kaspersky.com/about/press-releases/brazilian-malware-on-the-rise-kaspersky-discovers-new-local-banking-trojan-is-going-global) | Família brasileira e expansão internacional |
| S30 | [Securelist — Ghimob, 09/11/2020](https://securelist.com/ghimob-tetrade-threat-mobile-devices/99228/) | Associação técnica com Guildma e expansão mobile |
| S31 | [Securelist — Coyote, 08/02/2024](https://securelist.com/coyote-multi-stage-banking-trojan/111846/) | Cadeia de infecção e forte foco brasileiro |
| S32 | [Kaspersky — BRATA, 30/08/2019](https://www.kaspersky.com.br/blog/trojan-brasileiro-brata-espionar-smartphone-klsec/12251/) | Contexto histórico da família Android |
| S33 | [Cleafy — PixPirate, 2023](https://www.cleafy.com/cleafy-labs/pixpirate-a-new-brazilian-banking-trojan) | Malware mobile e automação de fraude Pix |
| S34 | [Microsoft — DEV-0537/LAPSUS$, 22/03/2022; atualização 2023](https://www.microsoft.com/en-us/security/blog/2022/03/22/dev-0537-criminal-actor-targeting-organizations-for-data-exfiltration-and-destruction/) | Técnicas e renomeação Strawberry Tempest |
| S35 | [CNN Brasil — Operação Dark Cloud, 16/08/2022](https://www.cnnbrasil.com.br/nacional/pf-faz-operacao-contra-suspeitos-de-ataque-hacker-no-ministerio-da-saude-em-2021/) | Fonte secundária sobre investigação transnacional |
| S36 | [CrowdStrike — alegações de USDoD](https://www.crowdstrike.com/en-us/blog/hacktivist-usdod-claims-to-have-leaked-threat-actor-list/) | Resposta do fornecedor afetado; distinguir alegação de evidência |
| S37 | [Krebs — prisão atribuída a USDoD, 18/10/2024](https://krebsonsecurity.com/2024/10/brazil-arrests-usdod-hacker-in-fbi-infragard-breach/) | Jornalismo investigativo; não equivale a sentença |
| S38 | [Agência Brasil/O Povo — Data Breach, 16/10/2024](https://www.opovo.com.br/noticias/brasil/2024/10/16/hacker-suspeito-de-invadir-sistemas-da-policia-federal-e-preso.html) | Reprodução de notícia sobre a operação policial |
| S39 | [BusinessTech — TransUnion, 2022](https://businesstech.co.za/news/cloud-hosting/569658/) | Explicita a autodeclaração brasileira de N4ughtysecTU |
| S40 | [CrowdStrike — SQUAB SPIDER](https://www.crowdstrike.com/en-us/adversaries/squab-spider/) | Exemplo de alvo latino-americano sem origem brasileira estabelecida |
| S41 | [MITRE — Dark Caracal G0070](https://attack.mitre.org/groups/G0070/) | Contraprova à inclusão por mera atuação no Brasil |

### Leituras complementares localizadas

- [CrowdStrike — evolução de malware LATAM em 2024](https://www.crowdstrike.com/en-us/blog/latam-ecrime-malware-evolution-2024/): versões e nomenclatura Mispadu/URSA.
- [CrowdStrike — panorama LATAM 2025](https://www.crowdstrike.com/en-us/blog/2025-latam-threat-landscape-report-deep-dive/): contexto regional; não confundir “baseado em” com “ataca a região”.
- [Agência Gov/PF — Operação Grandoreiro, 30/01/2024](https://agenciagov.ebc.com.br/noticias/202401/pf-combate-organizacao-criminosa-que-praticava-fraudes-bancarias-eletronicas-contra-vitimas-no-exterior): registro institucional em português.
- [Securelist — SambaSpy, 2024](https://securelist.com/sambaspy-rat-targets-italian-users/113851/): antecedente da investigação de Sorillus.
- [ESET — Amavaldo, 01/08/2019](https://www.welivesecurity.com/2019/08/01/banking-trojans-amavaldo/): método de diferenciação das famílias bancárias.

## B12. Limitações e entregáveis da base brasileira — versão 1

Esta versão entrega o inventário integral dos 11 registros BR do snapshot, revisão de registros sem país, fichas prioritárias, famílias adjacentes, relações documentadas, cronologia, plano de coleta, hipóteses defensivas e bibliografia comentada. Não contém análise executada de binários, validação de C2 ativo, aquisição de dados vazados, contato com atores ou identificação civil de pessoas.

Há quatro limites materiais: fichas de fornecedores parcialmente públicas; um artigo primário técnico não recuperado; dependência de fontes secundárias em parte dos eventos policiais; e ausência de evidência suficiente para quatro rótulos históricos. Ausência de observação nesta pesquisa não prova inatividade. O passo seguinte mais valioso é resolver essas lacunas e os aliases disputados antes de ampliar a contagem de “atores brasileiros”.

---

## B13. Apreciação estratégica Brasil–LATAM

### B13.1 Juízos centrais

**J1 — A investigação regional deve acompanhar funções econômicas, além de nomes de grupos. Confiança moderada.** O inventário brasileiro anterior reúne desenvolvimento, distribuição, acesso inicial, fraude e extorsão. A hipótese de trabalho é que conexões entre fornecedores e clientes explicam parte das semelhanças técnicas que catálogos tratam como identidade. Não há base para desenhar uma cadeia única ligando todos os atores citados. Uma relação deve ser demonstrada por campanha e período.

**J2 — A agenda financeira não cobre a agenda de espionagem. Confiança alta quanto à existência das duas; indeterminada quanto à participação relativa.** As fichas brasileiras anteriores e os novos casos regionais documentam objetivos distintos. Não se pode estimar proporções com uma coleção heterogênea de relatórios. A prioridade de um banco e a de um ministério não devem ser determinadas pela mesma contagem de nomes.

**J3 — Nacionalidade é uma hipótese separada da atribuição técnica. Confiança alta como princípio analítico.** Identificar uma família, uma campanha e um operador são três resultados diferentes. Idioma de código, horário, instituição imitada, ASN e moeda de cobrança podem orientar coleta; isoladamente não estabelecem cidadania, residência nem comando estatal. O achado mais útil pode ser “mesmo fornecedor de distribuição”, sem qualquer conclusão geográfica.

**J4 — A continuidade deve ser provada.** Troca de nome, ausência de publicação ou operação policial não demonstram, por si, encerramento ou sobrevivência de uma organização. Acompanhamento precisa distinguir último evento observado, última divulgação e última revisão da ficha. As prioridades abaixo são escolhas de pesquisa, não declarações de atividade atual de todos os nomes.

### B13.2 Três universos que não devem ser somados

| Universo | Critério de entrada | Unidade adequada | Erro a evitar |
|---|---|---|---|
| Ecossistema de origem ou base brasileira | Atribuição publicada com fundamento identificável | Operador ou conjunto de intrusões | Nacionalizar todo malware utilizado |
| Ameaças contra Brasil/LATAM | Vítimas ou alvos regionais documentados | Campanha e organização atingida | Presumir origem local pelo país atacado |
| Infraestrutura localizada na região | Hospedagem, domínio, serviço ou intermediário | Recurso técnico com intervalo temporal | Transformar servidor comprometido em sede do grupo |

Uma mesma campanha pode ocupar os três universos, mas isso exige três evidências. “LATAM” também não resolve a unidade geográfica: alguns fornecedores incluem Caribe, territórios e mercados comerciais diferentes. Conservar a definição original em cada estatística. Não converter “Américas” em “América Latina” quando a fonte não discrimina os países.

## B14. Fichas regionais adicionais

As quatro fichas seguintes ampliam a agenda de investigação; não são uma lista exaustiva das APTs presentes na região. O campo “atualidade” descreve a evidência lida, não um certificado de atividade em tempo real.

### B14.1 BlindEagle / APT-C-36

**Base factual:** Kaspersky, 19/08/2024, documenta campanhas desde pelo menos 2018 contra Colômbia, Equador, Chile, Panamá e outros países. Os objetivos incluem espionagem e roubo financeiro. A cadeia utiliza phishing e RATs públicos, com variações entre campanhas. Em maio de 2024, foram observadas strings em português e hospedagem brasileira; a própria fonte apresenta colaboração ou terceirização como possibilidade, não conclusão. [S42]

**Classificação:** conjunto de campanhas regionais; origem brasileira não estabelecida por essa evidência. **Atualidade:** relatório de 2024; requer atualização antes de qualificar a atividade presente.

**Pergunta investigativa:** a mudança linguística acompanha mudança de infraestrutura, configuração e distribuição, ou apenas adoção de um componente? **Discriminante proposto:** comparar artefatos anteriores e posteriores à mudança com cronologia e proveniência. RAT público compartilhado tem baixo poder de atribuição. Um vínculo que desapareça ao remover componentes reutilizados deve ser rebaixado.

**Decisão recomendada:** abrir caso regional próprio, com uma hipótese subsidiária de fornecimento lusófono; não incorporá-lo automaticamente à lista de atores brasileiros.

### B14.2 Machete

**Base factual:** ESET, 06/08/2019, descreve espionagem com ferramentas Python contra governos latino-americanos. Entre março e maio de 2019 observou mais de 50 computadores comprometidos; a distribuição da amostra concentrou-se em Venezuela e Equador, com Colômbia e Nicarágua. Documentos roubados eram reutilizados como iscas, em alguns casos no mesmo dia. A coleta incluía arquivos de escritório e de sistemas geográficos. [S43]

**Classificação:** caso histórico de espionagem regional; essa fonte não estabelece nacionalidade dos operadores. **Atualidade:** o título “continua ativo” refere-se a 2019.

**Pergunta investigativa:** existe continuidade posterior sustentada por artefatos e procedimentos, ou apenas repetição de descrições antigas? **Discriminante proposto:** documento reutilizado com sequência temporal demonstrável, configuração e componentes consistentes. Tema governamental sozinho é insuficiente.

**Decisão recomendada:** usar como modelo de investigação de circulação documental. Procurar a origem de uma isca pode revelar um comprometimento anterior; não identificar o remetente aparente como cúmplice.

### B14.3 FamousSparrow / SparroWocky

**Base factual:** ESET, 17/09/2026, relata foco latino-americano desde meados de 2025 e adoção de SparroWocky desde agosto daquele ano. Documenta entidades governamentais na Argentina, Equador, Guatemala, Honduras, Panamá, Peru, Porto Rico e Venezuela. Atribui o conjunto à espionagem alinhada à China. A associação técnica inclui implantação do novo backdoor por SparrowDoor. A fonte mantém Salt Typhoon separado e considera a natureza do vínculo com Earth Estries não resolvida. [S44]

**Classificação:** ator estrangeiro relevante para a região; não é evidência de origem brasileira nem, nessa lista, de vítima brasileira. **Atualidade:** publicação técnica de setembro de 2026.

**Pergunta investigativa:** organizações brasileiras conectadas aos alvos regionais compartilham correspondência, identidade ou serviços expostos que justifiquem uma busca defensiva? Isso é hipótese de exposição, não alegação de comprometimento.

**Decisão recomendada:** priorizar no eixo governamental e diplomático. Não fundir aliases por associação jornalística. A explicação geopolítica proposta pelo fornecedor permanece interpretação, distinta dos artefatos observados.

### B14.4 Earth Krahang

**Base factual:** Trend Micro, 18/03/2024, descreve monitoramento desde 2022, com exploração de servidores públicos, phishing e abuso de infraestrutura governamental comprometida para atingir outras entidades. O relatório registra alcance mundial, inclusive América, e conexões com Earth Lusca, mas mantém Earth Krahang como conjunto separado pela infraestrutura e pelos backdoors próprios. [S45]

**Classificação:** caso comparativo de espionagem e abuso de confiança entre governos. Não atribuímos países latino-americanos específicos a partir da categoria ampla “America”. **Atualidade:** evidência de 2024.

**Pergunta investigativa:** uma mensagem autenticada de um parceiro governamental reflete comunicação legítima ou uso indevido de uma conta comprometida? **Discriminante proposto:** autorização do remetente, contexto da conversa, anomalias de sessão e execução posterior no destinatário.

**Decisão recomendada:** incluir o padrão nos cenários de defesa interinstitucional; manter a atribuição do incidente aberta até haver evidência específica.

### B14.5 Relações: o que o mapa pode afirmar

| Relação | Status nesta versão | Tratamento |
|---|---|---|
| BlindEagle ↔ APT-C-36 | Alias publicado em S42 | Registrar equivalência com a fonte e a data |
| BlindEagle ↔ fornecedor lusófono | Hipótese sugerida pelos indícios de S42 | Não converter em identidade ou nacionalidade |
| FamousSparrow → SparrowDoor/SparroWocky | Uso e transição publicados em S44 | Relação ator–ferramenta; não contar três atores |
| FamousSparrow ↔ Earth Estries | Vínculo de natureza incerta em S44 | Manter entidades separadas |
| FamousSparrow ↔ Salt Typhoon | Equivalência não adotada pela fonte S44 | Não fazer fusão automática |
| Earth Krahang ↔ Earth Lusca | Conexões, com separação analítica em S45 | Registrar relação, não alias |
| Machete ↔ atividade em 2026 | Não estabelecida pela fonte histórica | Pendência de atualização |

## B15. Exposição regional e setorial

### B15.1 Evidência quantitativa delimitada

O Microsoft Digital Defense Report 2025 apresenta a seguinte contagem de dispositivos Windows afetados por Lumma entre **16/03 e 16/05/2025**, na visibilidade do fornecedor. [S46, páginas impressas 25–26]

| País | Dispositivos na amostra |
|---|---:|
| Brasil | 21.137 |
| Argentina | 10.486 |
| México | 9.634 |
| Colômbia | 8.303 |
| Peru | 6.618 |
| Chile | 5.606 |
| Venezuela | 2.617 |
| Equador | 2.394 |
| República Dominicana | 1.918 |
| Bolívia | 1.415 |

Isso mede uma família, plataforma, janela e cobertura específicas. Não mede todos os incidentes, vítimas únicas humanas, perdas, taxas por habitante ou capacidade nacional de defesa. A tabela justifica investigar exposição a roubo de credenciais; não permite classificar os países como “mais inseguros”. Não extrapolar os números para 2026.

### B15.2 Matriz de decisões por setor

A matriz abaixo é **proposta analítica** para orientar coleta. Não representa taxas observadas nem afirma que um grupo específico atacou todas essas categorias.

| Contexto | Pergunta prioritária | Evidência a solicitar em ambiente autorizado | Consequência prática |
|---|---|---|---|
| Bancos, fintechs e pagamentos | A fraude depende de dispositivo, sessão, identidade ou processo comercial? | Eventos de autenticação, sessão e transação, contexto do dispositivo | Diferenciar infecção, tomada de conta e autorização induzida |
| Governo e diplomacia | Quais documentos e relações institucionais têm valor de inteligência? | Acessos a correio e repositórios, encaminhamentos, eventos de identidade | Avaliar exposição de correspondentes e documentos |
| Saúde e municípios | Qual dependência pode interromper atendimento? | Inventário de serviços, fornecedores, acessos remotos e recuperação | Priorizar continuidade e contenção de identidade |
| Energia, mineração e indústria | O incidente está no escritório ou alcançou a operação? | Separação IT/OT, acessos de manutenção e estações intermediárias | Não declarar impacto industrial apenas pela atividade econômica da vítima |
| Varejo e adquirência | O problema está no checkout, terminal, integração ou conta administrativa? | Mudanças de software, manutenção e trilhas transacionais | Delimitar população exposta e mecanismo de perda |
| Hotelaria e turismo | A cadeia de reservas permite propagação por parceiros? | Correio, plataformas, identidade e integrações | Investigar abuso de confiança comercial |
| Universidades e pesquisa | Há objetivo financeiro, acesso institucional ou coleta de pesquisa? | Identidades federadas, repositórios e serviços compartilhados | Evitar concluir motivação apenas pelo setor |

### B15.3 Cobertura geográfica e lacunas

Brasil tem cobertura aprofundada nas seções anteriores. O novo eixo andino e centro-americano deriva sobretudo de fichas de espionagem, enquanto México e Cone Sul aparecem também na telemetria financeira. Essa diferença reflete o corpus selecionado, não necessariamente a distribuição real da ameaça. Paraguai, Uruguai e vários países caribenhos não receberam fichas nacionais nesta versão; isso é lacuna, não ausência de atividade.

Um futuro capítulo nacional deve reunir, por período comparável, avisos de resposta a incidentes, comunicados das vítimas, pesquisa técnica e dados setoriais. Não produzir pontuações de risco nacional combinando detecções de antivírus, anúncios de extorsão e notificações policiais: os denominadores e os processos de observação são diferentes.

## B16. Economia criminal: modelo de investigação

Este é um **modelo de funções**, baseado na necessidade de separar papéis; não um organograma factual de alianças entre os nomes do dossiê.

| Função | Objeto que pode circular | Questão que separa funções | Evidência mínima desejável |
|---|---|---|---|
| Desenvolvimento | Código, painel, atualizações | Quem mantém o produto e quem apenas utiliza? | Histórico de versões e suporte com proveniência |
| Distribuição | Campanhas, tráfego, entrega | Quem controla a entrega até o primeiro estágio? | Encadeamento temporal entre distribuição e amostra |
| Acesso inicial | Credenciais, sessões, acesso remoto | Quem obteve e quem passou a operar o acesso? | Mudança de comportamento com registros correlacionados |
| Operação | Coleta, movimento e execução | Há continuidade da mesma equipe durante a intrusão? | Procedimentos recorrentes além de ferramentas comuns |
| Monetização | Fraude, extorsão, venda de dados | O acesso foi usado, revendido ou apenas anunciado? | Evento financeiro ou confirmação independente do impacto |
| Serviços auxiliares | Hospedagem, proteção de binários, suporte | Serviço compartilhado explica a semelhança? | Artefatos de contratação ou administração corroborados |

O valor analítico está nas transições. Uma nova ferramenta pode indicar atualização do fornecedor; uma nova infraestrutura pode indicar mudança de operador; uma nova demanda de resgate pode indicar revenda de acesso. Nenhum desses sinais isolados decide a questão.

**Teste de relação comercial:** procurar evidência de oferta, entrega e uso em momentos compatíveis. Um anúncio sem execução demonstra, no máximo, uma alegação de capacidade. Um arquivo com o mesmo empacotador demonstra característica técnica compartilhada, não contrato. Um endereço de pagamento pode ser de processador ou serviço; não ligar identidade civil sem suporte independente.

**Teste de reorganização após interrupção:** separar desaparecimento da infraestrutura, fim da distribuição, cessação das fraudes e perda de capacidade dos operadores. Uma operação pode interromper uma camada e deixar outras disponíveis. A pesquisa deve registrar o mecanismo atingido e o período observado antes de falar em “grupo desmantelado”.

**IA:** alegações de automação ou geração por IA devem permanecer vinculadas à evidência da fonte. Qualidade de tradução, estilo de comentário e velocidade de campanha não provam uso de IA. Para a defesa, medir mudanças observáveis em volume, personalização e tempo entre variantes é mais útil que atribuir causalidade sem validação.

## B17. Prioridades de inteligência e plano de coleta

### B17.1 Requisitos prioritários

As prioridades são propostas para Deivin iniciar uma carteira de investigação. Não há coleta executada em infraestrutura de terceiros nem validação de acesso ativo nesta versão.

| ID | Pergunta | Prioridade | Produto de encerramento | Condição que impede conclusão |
|---|---|---|---|---|
| PIR-BR-01 | Quais rótulos brasileiros representam entidades distintas? | Alta | Matriz de equivalência com fonte por relação | Aliases sustentados apenas por agregadores |
| PIR-BR-02 | Quais funções ligam distribuição, acesso e fraude? | Alta | Grafo de relações temporais comprovadas | Ferramenta comum tratada como parceria |
| PIR-LA-01 | Que campanhas de espionagem têm exposição regional relevante? | Alta | Fichas com países, setores e datas observadas | Categoria “Américas” sem discriminação |
| PIR-LA-02 | Há conexão técnica brasileira em campanhas hispanófonas? | Média | Hipóteses concorrentes e evidência discriminante | Idioma ou hospedagem como único indício |
| PIR-OP-01 | Quais comportamentos podem ser detectados nos ambientes acompanhados? | Alta | Casos de uso com dados disponíveis e falsos positivos | Regras copiadas sem validar a telemetria |
| PIR-OP-02 | A publicação recente contém incidente novo? | Alta | Linha temporal de evento, coleta e divulgação | Artigo reciclado ou data editorial alterada |
| PIR-EST-01 | As intervenções mudaram capacidade ou só marca? | Média | Comparação antes/depois com janela definida | Ausência de notícias tomada como interrupção |

### B17.2 Ordem de coleta e independência

Começar pelas fontes originais ligadas em cada ficha. Registrar o que foi efetivamente lido: corpo integral, resumo, tabela ou apenas título. Em seguida, buscar a confirmação em outra origem de observação. Dois portais que reproduzem um relatório não são duas fontes independentes; dois fornecedores podem depender da mesma amostra pública. Documentar essa dependência explicitamente.

Para fatos policiais, separar comunicado de investigação, denúncia, decisão processual e condenação. Para fatos técnicos, separar amostra analisada, inferência do pesquisador e relato da vítima. Essas categorias podem apoiar aspectos diferentes do mesmo caso, sem se substituírem.

Consultas de descoberta podem combinar o nome canônico e os aliases com termos em português, espanhol e inglês: “campanha”, “campaña”, “intrusion”, “attribution”, “indicators”, “operación” e o período desejado. O resultado de busca é porta de entrada, não prova final. Salvar o título original ajuda a localizar versões migradas de sites.

### B17.3 Registro de evidência reutilizável

Cada proposição relevante deve ocupar uma linha própria, com os seguintes campos:

| Campo | Conteúdo esperado |
|---|---|
| `claim_id` | Identificador estável da proposição |
| `entity_id` e `entity_type` | Ator, campanha, malware, infraestrutura, organização ou evento |
| `claim` | Afirmação única, verificável e delimitada |
| `source_url`, título e autor | Origem consultável, evitando link para mera busca |
| `publication_date` | Data editorial da fonte |
| `observed_start` / `observed_end` | Intervalo de observação; usar desconhecido quando ausente |
| `retrieved_at` | Momento da coleta pelo analista |
| `evidence_kind` | Observação técnica, alegação, declaração institucional ou inferência |
| `source_dependency` | Fonte original da qual a publicação depende |
| `supports` / `contradicts` | Hipóteses favorecidas ou enfraquecidas |
| `confidence` / `rationale` | Grau de confiança com justificativa textual |
| `review_due` | Data ou condição para revisar |

Para arquivos públicos preservados, registrar SHA-256, caminho de aquisição e contexto. O hash protege a comparação entre cópias; não autentica sozinho o autor nem a veracidade do conteúdo. Preservar o original e trabalhar sobre cópia; alterações de anotação devem ser rastreáveis.

### B17.4 Confiança e linguagem estimativa

**Alta:** evidência direta e consistente para a afirmação específica, com alternativas relevantes examinadas. **Moderada:** base coerente, mas falta corroborar um elo importante ou há dependência de uma só perspectiva. **Baixa:** indícios fragmentários, ambíguos ou autodeclarados. **Não avaliada:** não houve evidência suficiente para julgamento.

Confiança não é probabilidade. Pode-se ter baixa confiança na avaliação de que um evento é provável. Nesta versão não são atribuídos percentuais subjetivos: não existe calibração que justifique precisão numérica. A ficha deve dizer o que mudaria o julgamento; apenas escrever “alta” não substitui fundamentação.

## B18. Hipóteses concorrentes e prevenção de erro

### B18.1 Exemplo: componente em português numa campanha regional

| Hipótese | O que esperar se verdadeira | O que a enfraquece |
|---|---|---|
| H1 — mesma equipe brasileira conduz a campanha | Continuidade de administração, procedimentos e artefatos exclusivos | Só o componente público mantém a semelhança |
| H2 — equipe regional contratou fornecedor lusófono | Componente semelhante em clientes com cadeias distintas | Evidência de administração integral por uma equipe |
| H3 — reaproveitamento de código | Correspondência com código disponível antes da campanha | Elementos privados e continuidade operacional independente |
| H4 — sinal enganoso ou incidental | Idioma sem correlação com outros atributos | Múltiplos sinais independentes e consistentes |

A matriz não decide qual hipótese é verdadeira; identifica que coleta seria útil. Priorizar evidência que diferencie hipóteses. Mais exemplos do mesmo indício fraco não equivalem automaticamente a maior confiança.

### B18.2 Falsos vínculos frequentes

- **Infraestrutura compartilhada:** IP, CDN ou hospedagem comum pode conectar milhares de clientes. Registrar domínio, caminho, certificado, intervalo e controle conhecido antes de atribuir significado.
- **Ferramentas de uso amplo:** um RAT, carregador ou ferramenta de administração comum não identifica operador. Procurar configuração, encadeamento e contexto.
- **Branding:** nome e avatar podem ser copiados, vendidos ou reaproveitados. Continuidade da conta não garante continuidade de quem a controla.
- **Vitimologia:** atacar bancos no Brasil não torna o ator brasileiro; atacar governo não prova motivação estatal.
- **Alegação de vazamento:** publicação pode conter dados antigos, agregados ou obtidos de outra fonte. Separar alegação, autenticidade da amostra e confirmação do incidente.
- **Amplificação editorial:** cem notícias podem derivar de uma única observação. A contagem de veículos não mede a força da evidência.

### B18.3 Identidade pública versus identidade civil

A investigação pode produzir inteligência útil sobre infraestrutura, capacidade e relações sem identificar uma pessoa. Se houver identificação civil publicada, associá-la ao evento e à condição processual descritos na fonte. Não inferir culpa de homônimos ou familiares, nem converter dados pessoais sem nexo em “enriquecimento” da ficha. O objetivo do registro é explicar a ameaça e sustentar decisões verificáveis.

## B19. Tradução para detecção e resposta

Estas são **hipóteses defensivas propostas**, não regras prontas nem técnicas observadas em todos os atores. Precisam de validação no ambiente monitorado, com autorização e dados suficientes.

| Hipótese | Telemetria necessária | Correlação relevante | Falso positivo ou limite | Resultado esperado |
|---|---|---|---|---|
| Isca institucional leva a execução indevida | E-mail, URL, download, árvore de processos | Mensagem → arquivo → processo → conexão | Sistemas legítimos também entregam anexos e atualizadores | Confirmar ou descartar encadeamento malicioso |
| Sessão obtida fora do dispositivo gerenciado é reutilizada | IdP, dispositivo, sessão e aplicações | Novo contexto de sessão seguido de acesso sensível | Viagem, VPN e renovação legítima | Delimitar identidades e recursos expostos |
| Conta parceira legítima transmite conteúdo malicioso | Mensagem completa, contexto da conversa, logs do destinatário | Remetente conhecido com destino ou comportamento novo | Mudança legítima de fornecedor | Notificar parceiro com evidência específica |
| Administração remota é abusada | Inventário RMM, instalação, sessões e aprovação | Nova ferramenta ou sessão sem chamado correspondente | Suporte emergencial autorizado | Distinguir uso indevido de suporte normal |
| Coleta de correio precede exfiltração | Auditoria de correio e identidade | Volume, escopo e destino incomuns para o usuário | Migrações e arquivamento | Identificar dados e intervalo afetados |
| Documento interno reaparece como isca | Hashes, versões, distribuição e contexto de publicação | Conteúdo e temporalidade compatíveis | Documento já era público | Identificar possível fonte de exposição anterior |

Para cada caso, definir previamente quais eventos podem faltar. Ausência de log de execução em um endpoint sem cobertura não é evidência de que o arquivo não executou. O produto deve distinguir “não detectado” de “não ocorreu”.

**Indicadores técnicos:** esta ampliação não inclui uma lista de IPs ou domínios como se fossem ativos. Os relatórios técnicos ligados contêm indicadores históricos; qualquer uso exige recuperar contexto, data, tipo e possibilidade de reutilização legítima. Uma lista sem validade temporal pode gerar bloqueios errados e atribuições frágeis.

**Encaminhamento:** observação técnica corroborada deve gerar uma pergunta operacional concreta — qual conta revogar, qual sistema examinar, qual dado pode ter sido exposto — antes de buscar um nome famoso para o incidente. A atribuição pode permanecer aberta enquanto a resposta avança.

## B20. Cenários prospectivos e sinais de revisão

Horizonte proposto: próximos seis meses a partir de 10/11/2026. São cenários para planejamento, não previsões quantitativas ou fatos observados.

| Cenário | Raciocínio analítico | Sinais que aumentariam sua relevância | Sinais que a reduziriam | Decisão preparatória |
|---|---|---|---|---|
| Expansão transfronteiriça de operações financeiras | Componentes podem ser adaptados sem conservar o mesmo operador | Localização consistente de iscas, instituições e fluxo financeiro em novo país | Tradução isolada sem implantação ou vítimas verificadas | Preparar monitoramento multilíngue e revisão de entidades |
| Acesso furtivo a correio governamental | Informação diplomática e redes de confiança oferecem valor além de perda financeira | Novos casos corroborados, coleta persistente e abuso de correspondentes | Campanhas sem sucesso ou sem continuidade demonstrada | Melhorar visibilidade de identidade e correio |
| Revenda de acesso após infecção comum | Um evento inicial pode ter consequências posteriores distintas | Mudança de operador e sequência de usos incompatíveis com objetivo inicial | Evidência de operação única e encerrada | Estender investigação a sessões e acessos derivados |
| Fragmentação ou mudança de marca após intervenção | Marca e capacidade não são a mesma unidade | Reaparecimento de administração ou componentes exclusivos | Evidência sustentada de perda da capacidade relevante | Acompanhar funções e artefatos, além do nome |
| Aumento de ruído atribucional | Tradução, ferramentas públicas e reutilização ampliam semelhanças | Mais equivalências sem evidência técnica independente | Publicações com amostras, cronologia e alternativas explícitas | Revisar fusões de atores antes de publicar |

O cenário de espionagem tem suporte contextual em relatos regionais: o resumo ESET referente a abril–setembro de 2025 já apontava governos latino-americanos como alvos de grupos alinhados à China. Isso sustenta a inclusão do tema na carteira; não demonstra a motivação específica de toda intrusão futura. [S47]

## B21. Programa de investigação de 30/60/90 dias

### Primeiros 30 dias — tornar a base auditável

Consolidar entidades e aliases sem destruir divergências entre fornecedores. Abrir um registro de proposições para os atores prioritários, com uma fila separada para os nomes não corroborados do Atlas. Resolver primeiro as alegações que alterariam a lista de atores brasileiros: localização operacional, origem da atribuição e equivalências disputadas. Produzir um relatório curto de correções e um grafo em que toda aresta tenha fonte e data.

**Critério de conclusão:** cada ficha prioritária tem uma pergunta, uma fonte original examinada, uma data de observação ou lacuna explícita, uma hipótese alternativa e um próximo passo definido. Não é necessário “resolver” a identidade de todos os atores para encerrar a etapa.

### Até 60 dias — aprofundar relações e utilidade defensiva

Selecionar poucos casos com melhor evidência, em vez de expandir indefinidamente a lista. Comparar artefatos já publicados, acompanhar novos relatórios e testar hipóteses de comportamento em telemetria autorizada, quando disponível. A investigação de origem brasileira e a investigação de espionagem contra LATAM devem ter registros distintos, conectados apenas quando houver evidência.

**Critério de conclusão:** cada relação priorizada foi confirmada, enfraquecida ou permaneceu inconclusiva por motivo específico; cada hipótese defensiva tem dados necessários, limitações e destinatário operacional. Resultados negativos também devem ser preservados para evitar repetição da coleta.

### Até 90 dias — reavaliar e publicar estimativas

Atualizar fichas com base em novos eventos, revisar aliases e produzir um balanço regional por setor e mecanismo. Distinguir mudança real da ameaça de mudança na cobertura das fontes. Reclassificar prioridades quando o custo de coleta superar o valor provável da informação.

**Critério de conclusão:** cada juízo estratégico tem sustentação, confiança, alternativas e gatilhos de revisão. O produto final deve explicar quais decisões ficaram melhores, não apenas quantos links foram acumulados.

### Métricas úteis

| Métrica | Cálculo ou observação | Por que importa |
|---|---|---|
| Cobertura de evidência | Proposições prioritárias com fonte original / total prioritário | Expõe dependência de agregadores |
| Atualidade verificável | Fichas com data do último evento conhecida / fichas revisadas | Evita confundir divulgação e atividade |
| Integridade das relações | Arestas com tipo, fonte e período / total de arestas | Evita grafo visualmente convincente e documentalmente fraco |
| Resolução de hipóteses | Hipóteses confirmadas, enfraquecidas e inconclusivas | Mede aprendizado, inclusive negativo |
| Utilidade operacional | Casos que mudaram busca, controle ou resposta | Relaciona inteligência a decisão |
| Tempo para corrigir | Intervalo entre evidência contraditória e revisão | Mede capacidade de abandonar conclusões erradas |

## B22. Fontes adicionais, controle de versão e limites

### B22.1 Bibliografia da ampliação

| ID | Fonte primária consultada | Uso e recorte |
|---|---|---|
| S42 | [Kaspersky/GReAT — BlindEagle flying high in Latin America, 19/08/2024](https://securelist.com/blindeagle-apt/113414/) | Motivações, países, RATs e limite dos indícios lusófonos |
| S43 | [ESET — Machete continua ativo, 06/08/2019](https://www.welivesecurity.com/br/2019/08/06/machete-continua-ativo-e-realizando-ciberespionagem-na-america-latina/) | Caso histórico de espionagem e reutilização de documentos |
| S44 | [ESET — Beware the SparroWock, 17/09/2026](https://www.welivesecurity.com/en/eset-research/beware-sparrowock-backdoor-bites-commands-catch/) | Campanha regional recente e limites das equivalências de atores |
| S45 | [Trend Micro/TrendAI — Earth Krahang, 18/03/2024](https://www.trendaisecurity.com/pt/resources-insights/trendai-security-blog/earth-krahang) | Abuso de confiança governamental; não discrimina LATAM no trecho geográfico utilizado |
| S46 | [Microsoft — Digital Defense Report 2025](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/Microsoft-Digital-Defense-Report-2025.pdf) | Páginas 25–26: dispositivos Windows afetados por Lumma, 16/03–16/05/2025 |
| S47 | [ESET — APT Report April–September 2025, comunicado de 06/11/2025](https://www.eset.com/us/about/newsroom/research/eset-research-apt-report-april-september-2025/) | Contexto de espionagem contra governos; resumo institucional, não reprodução integral do relatório |

As fontes S01–S41 permanecem na seção 11. As novas fichas usam as referências acima; modelos, prioridades, critérios e cenários são elaboração analítica deste dossiê. A amostra documental não permite uma contagem exaustiva de atores, participação de mercado criminal ou ranking nacional de risco.

### B22.2 O que mudou

Versão 2.0 acrescenta uma apreciação estratégica regional, quatro fichas, matriz de relações, recorte quantitativo de roubo de credenciais, agenda setorial, modelo de economia criminal, requisitos de inteligência, registro de evidências, hipóteses concorrentes, casos defensivos e plano de 90 dias. Preserva a auditoria original do APT4ALL e suas ressalvas. Nenhum registro foi alterado no GitHub.

### B22.3 Pendências materiais

A ampliação não é uma revisão integral de cada fonte da versão anterior. As lacunas já registradas — artigos inacessíveis, perfis truncados e rótulos históricos sem corroboradores — continuam abertas. Não há inventário completo de ransomware por país, análise de binários executada, identificação civil nova, confirmação direta com vítimas ou validação de infraestrutura ativa.

A cobertura recente é desigual entre atores e países. A publicação de 2026 sobre FamousSparrow não atualiza automaticamente os casos de 2019 e 2024. Um informe posterior pode alterar qualquer relação aqui descrita; por isso a revisão deve operar sobre proposições e evidências, e não sobre reputação dos nomes. Este material oferece uma base densa e auditável para investigação; não promete completude impossível em fontes abertas.


---

<a id="anexo-carteira"></a>
# Parte III — Carteira inicial de 12/11/2026

**Referência preservada. Os casos originais continuam identificados como LATAM-001 a LATAM-004. Consultar a Parte I para atualizações e os 15 casos adicionais. C1–C10 correspondem às seções da carteira anterior.**


**Pesquisa documental · 12/11/2026 · versão 1.0**

Documento operacional complementar ao dossiê Brasil–LATAM. Estado: pesquisa documental iniciada; sem análise própria de binários, acesso a telemetria privada, contato com atores ou monitoramento automatizado. As tarefas abaixo estão propostas, não concluídas. As fontes foram consultadas em 12/11/2026; a data de consulta não atualiza o período observado.

## C1. Mandato e decisões apoiadas

Investigar campanhas que atingem América Latina, independentemente da origem do operador. Manter o Brasil como parte do escopo regional. Objetivos: distinguir entidades e funções; identificar comportamentos úteis à defesa; avaliar conexões transfronteiriças; documentar lacunas que alterem decisões.

A unidade de trabalho é a campanha delimitada no tempo, ligada a atores e ferramentas apenas quando a evidência permite. Não contar malware como grupo. Não somar campanhas, detecções, dispositivos e vítimas como se fossem a mesma medida.

Prioridade significa ordem de pesquisa, não periculosidade universal. Sem uma organização consumidora definida, a carteira equilibra finanças, operações criminosas e espionagem. A seleção não é exaustiva nem representa ranking regional.

## C2. Carteira inicial

| Caso | Tema | Pergunta decisiva | Prioridade proposta | Estado |
|---|---|---|---|---|
| LATAM-001 | JanelaRAT: Brasil–México | As variantes nacionais permitem distinguir operadores ou apenas configurações? | Alta | Fonte técnica revisada; atribuição de operadores aberta |
| LATAM-002 | TA558: continuidade operacional | Quais características permanecem quando o payload muda? | Alta | Evidência histórica de mudança de ferramentas revisada |
| LATAM-003 | BlindEagle: conexões lusófonas | Há fornecedor comum, mesmo operador ou reutilização independente? | Média | Hipótese aberta; base de 2024 precisa atualização |
| LATAM-004 | FamousSparrow: governos LATAM | Quais evidências de campanha justificam buscas defensivas regionais? | Alta para governo | Fonte de setembro de 2026 revisada |

Manter apenas dois casos em aprofundamento simultâneo como limite de trabalho proposto. Iniciar LATAM-001 e LATAM-004; usar LATAM-002 e LATAM-003 como comparação e fila de coleta. Para um destinatário exclusivamente financeiro, antecipar LATAM-002.

## C3. LATAM-001 — JanelaRAT

**Fatos publicados:** Kaspersky descreve JanelaRAT como família derivada de BX RAT, direcionada a usuários financeiros latino-americanos. O relatório de 13/04/2026 distingue a versão 33 voltada ao Brasil de versões para o México. Documenta iscas de faturas, mudanças na entrega, DLL sideloading e interação com sessões bancárias. Sua telemetria registra 14.739 ataques no Brasil e 11.695 no México em 2025. Essas contagens não são número de organizações comprometidas ou pessoas únicas. [R1]

**Avaliação:** há base para investigar adaptação nacional; a fonte não resolve quantos operadores a executam. Confiança alta na existência da descrição técnica publicada; identidade dos operadores não avaliada.

**Hipóteses propostas:** H1, equipe única com variantes nacionais; H2, desenvolvedor comum com operadores distintos; H3, reutilização de código por equipes independentes.

**Coleta discriminante:** comparar cronologia de versões, configuração, infraestrutura administrativa e sequência de distribuição de artefatos publicados. Sem artefatos disponíveis, registrar a lacuna; não completar detalhes por analogia.

**Hipótese defensiva proposta:** correlacionar entrega por e-mail, instalação incomum e carregamento de biblioteca em diretório gravável pelo usuário. Comparar com instaladores legítimos antes de atribuir malícia. Oportunidade operacional: conectar investigação de endpoint ao contexto de fraude, quando ambos existirem e houver autorização.

**Encerramento:** relatório que separe características da família, da variante e do operador; associação entre operadores somente se houver evidência além do código comum.

## C4. LATAM-002 — TA558

**Fatos publicados:** Proofpoint descreve foco em falantes de português e espanhol, sobretudo LATAM. Em informe de 13/11/2025, relata que TA558 passou a favorecer Remcos RAT e XWorm, enquanto VenomRAT deixara de aparecer em sua telemetria de campanhas desde setembro. A ausência nessa cobertura não significa desaparecimento mundial. A sequência temporal não prova que a mudança foi causada pelo anúncio policial de novembro. [R2]

**Avaliação:** caso adequado para estudar continuidade de campanha após troca de ferramentas. Não classificar TA558 como inativo nem presumir sua atividade em novembro de 2026 usando apenas esse informe.

**Hipóteses propostas:** H1, mesmo operador substitui payload; H2, um distribuidor atende operadores diferentes; H3, campanhas semelhantes foram agrupadas com granularidade insuficiente.

**Coleta discriminante:** ordenar eventos por observação, identificar características persistentes de distribuição e contexto das iscas, procurar evidências publicadas posteriores. Separar ferramenta entregue de entidade distribuidora.

**Alias em revisão:** Kaspersky identifica RevengeHotels como TA558 em comunicado de setembro de 2025 [R5]. Registrar como equivalência atribuída à fonte, sem transformar automaticamente toda campanha histórica sob RevengeHotels no mesmo conjunto. O comunicado foi recuperado pela busca; sua abertura direta falhou nesta sessão.

**Hipótese defensiva proposta:** identificar execução originada de arquivo entregue por mensagem e seus processos subsequentes, independentemente do nome final do RAT. Ajustar à telemetria realmente disponível.

**Encerramento:** linha temporal que sustente continuidade, separação ou inconclusão; registrar explicitamente se há evidência posterior a 2025.

## C5. LATAM-003 — BlindEagle / APT-C-36

**Fatos publicados:** relatório Kaspersky de 19/08/2024 descreve campanhas financeiras e de espionagem em países como Colômbia, Equador, Chile e Panamá. Registra elementos em português e serviços brasileiros em uma campanha de maio de 2024, discutindo possível colaboração ou terceirização. Isso não estabelece origem brasileira. [R3]

**Avaliação:** a hipótese lusófona tem valor investigativo, mas a atualidade desta base é limitada. Não promover idioma, hospedagem ou RAT compartilhado a prova de nacionalidade.

| Hipótese | Evidência que ajudaria a discriminar |
|---|---|
| Mesmo operador | Continuidade administrativa e procedimentos específicos além da ferramenta |
| Fornecedor comum | Mesmo componente em cadeias operacionalmente distintas |
| Reutilização independente | Código publicamente disponível antes das campanhas |
| Sinal incidental | Ausência de continuidade nos demais atributos |

**Próxima coleta:** localizar pesquisa técnica posterior a 2024, recuperar a fonte original de qualquer nova alegação de origem e confrontar seu fundamento com as alternativas. Notícias sem artefatos podem gerar tarefas, não conclusões.

**Encerramento:** avaliação de vínculo com hipóteses concorrentes; resultado “não demonstrado” é aceitável. Não buscar identidade civil como condição para produzir inteligência útil.

## C6. LATAM-004 — FamousSparrow

**Fatos publicados:** ESET, 17/09/2026, descreve SparroWocky em campanhas contra governos latino-americanos desde pelo menos agosto de 2025. Lista Argentina, Equador, Guatemala, Honduras, Panamá, Peru, Porto Rico e Venezuela. Atribui o conjunto a FamousSparrow, alinhado à China; mantém Salt Typhoon separado por falta de indicadores técnicos de equivalência. [R4]

**Avaliação:** prioridade para organizações governamentais e parceiros com exposição relevante. A ausência do Brasil na lista dessa campanha não prova ausência de atividade histórica ou futura no país. A lista inclui Porto Rico conforme a fonte; não representa uma definição político-geográfica universal de LATAM.

**Perguntas:** quais evidências ligam implantes à campanha? Quais correspondentes ou serviços compartilhados ampliariam a exposição de uma organização específica? Essa segunda pergunta é hipótese defensiva, não afirmação de que parceiros foram comprometidos.

**Coleta discriminante:** separar evidência técnica de atribuição da interpretação geopolítica; revisar a bibliografia de campanhas anteriores e o relatório ESET abril–setembro de 2026, localizado nesta pesquisa [R6], antes de declarar cobertura atual completa.

**Hipótese defensiva proposta:** em ambiente autorizado, examinar identidade, servidores expostos e acesso anormal a correspondência sensível. Só selecionar técnicas específicas após confirmar sua presença na campanha e a disponibilidade de logs.

**Encerramento:** nota de exposição por organização ou setor, apoiada em superfícies e dados conhecidos; nenhuma fusão de aliases baseada apenas em associações editoriais.

## C7. Registro inicial de afirmações

Confiança abaixo refere-se ao suporte documental da proposição delimitada, não à verificação independente dos incidentes pelo analista.

| ID | Proposição | Referência | Confiança | Limite |
|---|---|---|---|---|
| C001 | Há variantes JanelaRAT direcionadas a Brasil e México | R1 | Alta | Não resolve identidade dos operadores |
| C002 | A Proofpoint observou mudança de payloads em TA558 em 2025 | R2 | Alta | Não estabelece causalidade nem estado atual |
| C003 | BlindEagle apresentou indícios lusófonos em campanha de 2024 | R3 | Alta | Origem brasileira não demonstrada |
| C004 | ESET documentou espionagem governamental regional por FamousSparrow | R4 | Alta | Atribuição do fornecedor; cobertura delimitada |
| C005 | RevengeHotels e TA558 são equivalentes segundo Kaspersky | R5 | Moderada nesta coleta | Comunicado via busca; validação da abrangência pendente |
| C006 | O relatório ESET abril–setembro de 2026 está disponível no índice | R6 | Alta para disponibilidade | Conteúdo integral ainda não revisado |

Não preencher “último ataque” com a data do artigo. Preservar para cada evidência: URL, título, autor, data editorial, intervalo observado, data da coleta, origem da observação, trecho parafraseado, alternativas e próxima revisão.

## C8. Primeira rodada de trabalho

| Ordem | Tarefa | Caso | Entrega | Situação |
|---|---|---|---|---|
| 1 | Verificar conteúdo original e recorte temporal das fontes iniciais | Todos | Registro C001–C006 | Executado nos limites declarados |
| 2 | Localizar e examinar material adicional sobre variantes nacionais | 001 | Comparação com evidências por atributo | Pendente |
| 3 | Ler o relatório ESET abril–setembro de 2026 | 004 | Atualização da cronologia | Localizado, leitura pendente |
| 4 | Buscar campanhas posteriores a 2025 e revisar alias RevengeHotels | 002 | Matriz de continuidade | Pendente |
| 5 | Atualizar indícios lusófonos e testar hipóteses concorrentes | 003 | Nota de atribuição | Pendente |
| 6 | Relacionar achados à telemetria de uma organização consumidora | 001/004 | Requisitos de hunting | Depende do ambiente; não bloqueia pesquisa pública |

## C9. Regras de decisão

Promover uma pista quando houver nova evidência que diferencie hipóteses. Rebaixar quando o vínculo depender apenas de ferramenta pública, idioma, ASN ou repetição editorial. Encerrar como inconclusivo quando a informação pública disponível não resolver o elo essencial, registrando o que reabriria o caso.

Ransomware, acesso inicial, mobile e hacktivismo continuam no escopo futuro, mas não ganharam casos completos nesta rodada. A expansão deve usar o mesmo requisito de qualidade: fontes originais, recorte temporal, evidência regional e decisão apoiada. Evitar preencher todos os países com fichas superficiais apenas para produzir um mapa completo.

Métricas propostas: proporção de afirmações com fonte original examinada; relações com evidência e período; hipóteses efetivamente discriminadas; decisões defensivas viabilizadas; tempo para corrigir uma conclusão. Volume de links não mede qualidade.

## C10. Fontes e acesso

- **R1 — Kaspersky/GReAT, 13/04/2026:** [JanelaRAT: a financial threat targeting users in Latin America](https://securelist.com/janelarat-financial-threat-in-latin-america/119332/). Conteúdo técnico recuperado. Dados quantitativos referem-se a 2025.
- **R2 — Proofpoint, 13/11/2025:** [Security brief: VenomRAT is defanged](https://www.proofpoint.com/us/blog/threat-insight/security-brief-venomrat-defanged). Corpo e data consultados.
- **R3 — Kaspersky/GReAT, 19/08/2024:** [BlindEagle flying high in Latin America](https://securelist.com/blindeagle-apt/113414/). Base histórica consultada no dossiê e URL reaberta nesta rodada.
- **R4 — ESET, 17/09/2026:** [Beware the SparroWock](https://www.welivesecurity.com/en/eset-research/beware-sparrowock-backdoor-bites-commands-catch/). Atribuição, países e limites de equivalência consultados.
- **R5 — Kaspersky, 16/09/2025:** [Return of RevengeHotels](https://any.latam.kaspersky.com/about/press-releases/kaspersky-discovers-the-return-of-revengehotels-leveraging-ai-in-attacks-on-brazilian-hotels). Texto do comunicado recuperado por busca; abertura direta retornou timeout. Não tratado como relatório técnico integral.
- **R6 — ESET:** [Índice de Threat Reports](https://www.welivesecurity.com/en/threat-reports/). Localiza o APT Activity Report Q2 2026–Q3 2026. O relatório integral permanece tarefa de coleta.

Esta carteira é um produto distinto do dossiê, destinado à execução e acompanhamento. Nenhuma tarefa futura foi agendada automaticamente e nenhuma alteração foi publicada no APT4ALL.

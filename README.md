----

<div align="center">
<h6>
░██████╗░█████╗░███████╗████████╗░██╗░░░░░░░██╗░█████╗░██████╗░███████╗░██████╗
██╔════╝██╔══██╗██╔════╝╚══██╔══╝░██║░░██╗░░██║██╔══██╗██╔══██╗██╔════╝██╔════╝
╚█████╗░██║░░██║█████╗░░░░░██║░░░░╚██╗████╗██╔╝███████║██████╔╝█████╗░░╚█████╗░
░╚═══██╗██║░░██║██╔══╝░░░░░██║░░░░░████╔═████║░██╔══██║██╔══██╗██╔══╝░░░╚═══██╗
██████╔╝╚█████╔╝██║░░░░░░░░██║░░░░░╚██╔╝░╚██╔╝░██║░░██║██║░░██║███████╗██████╔╝
╚═════╝░░╚════╝░╚═╝░░░░░░░░╚═╝░░░░░░╚═╝░░░╚═╝░░╚═╝░░╚═╝╚═╝░░╚═╝╚══════╝╚═════╝░
</div>
</h6>

----

<details>
  <summary><b> 1. Observabilidade </b></summary>
  <div align="left">

<br>

<details>
  <summary><b> 1.1. Prometheus - Referência: <a href="https://prometheus.io/docs/introduction/overview/"> Documentação Técnica</a></b></summary>
  <div align="left">
    
<br>
    
  <details>
  <summary> 1.1.1. Glossário </summary>
  <div align="Center">

<br>

| Termo | Descrição |
|-------|-----------|
| Alerting Rule | Regra baseada em PromQL que dispara um alerta quando uma condição é satisfeita. | 
| Alertmanager | Componente separado responsável por gerenciar alertas enviados pelo Prometheus. |
| Counter | Métrica cumulativa que só aumenta, para contagem de eventos. |
| Exporter | Software auxiliar que expõe métricas de sistemas que não suportam nativamente o formato prometheus. (Node_exportar, mysql_exporter). |
| Federação | Recurso que permite um servidor Prometheus coletar subconjunto de métricas de outro servidor Prometheus. | 
| Gauge | Métrica que pode subir ou descer livremente. |
| Histogram | mètrica que amostra observações e as agrupa em buckets configuráveis. | 
| Instant Vector | Conjunto de Séries Temporais Contendo um único valor para cada série em um dado momento. | 
| Label | Par Chave-Valor que permite dimensionar uma métrica, diferenciando séries temporais dentro da mesma métrica. |
| Métrica | Medida numérica de algum aspecto do sistema. |
| Prometheus | Sistema de monitoramento e alerta, de código aberto. Coleta e Armazena Métricas como Séries Temporais. |
| PromQL | Linguagem de Consulta Funciona usada para selecionar e agregar dados. | 
| Pushgateway | Componente intermediário que permite que jobs de curta duração (batch), enviem métricas via Push. | 
| Range Vector | Conjunto de Séries Temporais contendo intervalo de valores ao longo do tempo. |
| Recording Rule | Regra que pré-computa expressoes PromQL frequentes ou custosas, e salva o resultado como uma nova série temporal. | 
| Remote Write / Remote Read | Recursos que permitem enviar ou ler dados de armazenamentos externos (Thanos, Cortex, Mimir). |
| Retention | Período de tempo pelo qual os dados são mantidos localmente antes de serem descartados. | 
| Sample | Único ponto de dado dentro de uma série temporal. Composto por um valor float64 e um timestamp em milissegundos. |
| Scrape | Processo de busca de métricas, ativamente de um endpoint. (Pull) |
| Service Discovery | Mecanismo para descobrir Targets automaticamente. | 
| Silence | Configuração Temporária no Alertmanager para suprimir notificações de determinados alertas. |
| Summary | Similar ao Histogram, mas calcula quantis diretamente no cliente ao longo de uma janela deslizante. | 
| Target | Endpoint monitorado pelo Prometheus. |
| Time Series | Fluxo de valores numéricos associados a um timestamp, identificado por um nome de métrica e um conjunto de chaves-valor (labels). |
| Time Series Data Base (TSDB) | Banco de dados de séries temporais embutido no Prometheus. |
| Write Ahead Log (WAL) | Log usado pelo TSDB para garantir durabilidade dos dados antes de serem persistidos definitivamente. |

<br>

  </div>
  </details>        
    
  <details>
  <summary> 1.1.2. Boas Práticas </summary>
  <div align="Center">

<br>

| Objetivo | Diretriz | Explicação |
|----------|----------|------------|
| Alertas | Alertar sobre sintomas, não sobre cada causa | Erros, latência e indisponibilidade impactam o usuário. Alertar sobre causas gera ruído e falsos positivos. |
| Alertas | Basear alertas em SLOs e Burn Rate | Mede o consumo do error budget, o que é mais significativo do que limites fixos arbitrários. |
| Alertas | Garantir que todo alerta seja acionável | Se ninguém precisar agir, não deve ser alerta. Evitando fadiga de alertas. | 
| Alertas | Incluir labels e annotations completos | Use severity e team nos labels, e summary, description e runbook_url nas annotations, para acelerar a resposta. |
| Alertas | Usar for: para evitar disparos por picos momentâneos | A condição precisa persistir por um tempo mínimo antes de notificar. |
| Alertas | Usar o Alertmanager para agrupar, deduplicar, silenciar e rotear | Configurar inhibition rules para evitar tempestades de alertas quando uma causa raiz dispara vários. |
| Armazenamento | Definir retenção por tempo e/ou tamanho | Use --storage.tsdb.retention.time e --storage.tsdb.retention.size. O TSDB local é indicado para curto e médio prazo. |
| Armazenamento | Fazer snapshots do TSDB quando precisar de backup | Permite restaurar dados em caso de falha ou migração. |
| Armazenamento | Usar remote write para retenção longa | Envie os dados para Thanos, Mimir, Cortex, VictoriaMetricas etc. em vez de estender o armazenamento local. |
| Armazenamento | Usar SSD e dimensionar recursos pelo número de séries ativas | Memória e disco crescem com a quantidade de séries, e o desempenho de I/O afeta consultas e compactação. |
| Cardinalidade | Evitar labels com valores ilimitados | user_id, email, request_id, IP de Cliente e URLs completas criam séries demais e esgotam memória e desempenho. |
| Cardinalidade | Manter poucas dimensões, com valores previsíveis | Cada combinação única de labels gera uma nova série temporal, e a cardinalidade é a principal causa de problemas. |
| Cardinalidade | Não pré-calcular na métrica o que o PromQL agrega | Guarde o valor bruto (ex.: total) e deixe a consulta somar ou calcular, evitando séries redundantes. |  
| Cardinalidade | Normalizar caminhos de rotas | Use "/users/:id" em vez de "/users/12345", para manter poucas combinações de labels. |
| Coleta (Scraping) | Definir sample_limit e label_limit por job | Protege o servidor contra explosões de cardinalidade causadas por uma aplicação mal instrumentada. |
| Coleta (Scraping) | Filtrar com relabel_configs e metric_relabel_configs | Descarte alvos, métricas e labels desnecessários antes do armazenamento, reduzindo volume e custo. |
| Coleta (Scraping) | Manter scrape_interval consistente (15s a 60s) | Intervalos muito curtos aumentam o custo de armazenamento e carga sem ganho real de informação. |
| Coleta (Scraping) | Monitorar a métrica up de cada alvo | Indica se o alvo está respondendo e permite alertar sobre falhas de coleta. |
| Coleta (Scraping) | Preferir Pull e Usar o Pushgateway só para jobs Batch | O modelo pull facilita detectar alvos fora do ar. O pushgateway é indicado apenas para tarefas de curta duração. |
| Coleta (Scraping) | Usar o service discovery em vez de listas estáticas | Kubernetes, Consul, EC2 etc. mantêm a lista de alvos atualizada automaticamente. |
| Desempenho de Consultas | Agregar removendo labels irrelevantes | sum without (instance) reduz a cardinalidade do resultado e simplifica o uso. |
| Desempenho de Consultas | Seguir a convenção nível:metrica:operacoes | Ex.: job:http_requests:rate5m. Deixa claro o que a regra calcula e em qual nível de agregação. |
| Desempenho de Consultas | Usar recording rules para consultas caras ou frequentes | Pré-Calculam resultados usados em dashboards e alertas, reduzindo a carga na hora da consulta. |
| HA e Escala | Considerar o Prometheus Operator em Kubernetes | Gerencia a configuração por meio de CRDs (ServiceMonitor, PodMonitor, PrometheusRule). | 
| HA e Escala | Dividir por sharding funcional | Um prometheus por equipe ou domínio costuma ser mais simples do que escalar um único servidor. |
| HA e Escala | Rodar duas réplicas idênticas coletando os mesmos alvos | As réplicas não compartilham estado, então uma assume se a outra falhar. |
| HA e Escala | Usar federação hierárquica ou remote write para consolidar | Reúne dados de vários servidores em uma visão global. |
| Instrumentação | Expor métrica de versão e build | O padrão app_build_info{version"1.2.3"} 1 perfime correlacionar problemas com deploys. |
| Instrumentação | Inicializar counters com zero | A série passa a existir desde o início, evitando lacunas em rate() e alertas que nunca disparam. |
| Instrumentação | Instrumentar as fronteiras da aplicação | Requisições recebidas, chamadas a bancos e APIs externas e filas são os pontos onde os problemas costumam aparecer. |
| Instrumentação | Seguir RED para serviços e USE para recursos | RED: Rate, Erros, Duration. USE: Utilization, Saturation, Errors. Garantem cobertura dos sinais essenciais. |
| Nomenclatura | Incluir a unidade no nome, em unidades base | Use _seconds, _bytes, _meters, nunca milissegundos ou kilobytes para que as métricas sejam consistentes e comparáveis. |
| Nomenclatura | Representar uma única grandeza por nome | Misturar grandezas (Como tempo e bytes) sob o mesmo nome torna agregações e interpretações incorretas. |
| Nomenclatura | Terminar counters com _total e razões com _ratio | O sufixo indica o tipo e o significado da métrica, sem precisar consultar a documentação. |
| Nomenclatura | Usar snake_Case com prefixo da aplicação ou domínio | Facilita a descoberta e evita colisões entre aplicações. |
| Operação | Manter Prometheus e Exporters atualizados | Traz correções de segurança, melhorias de desempenho e novos recursos. |
| Operação | Monitorar o próprio Prometheus | Acompanhar métricas prometheus_tsdb_head_series, scrape_duration_seconds, prometheus_rule_evaluation_failures_total, memória e disco. |
| Operação | Padronizar Dashboards no Grafana com Variáveis | Variáveis como $job e $instance permitem reutilizar o mesmo painel em vários serviços. | 
| Operação | Testar regras de alerta com promtool test rules | Garante que os alertas disparem nas condições esperadas. |
| Operação | Validar com promtool no CI | Usar promtool check config e promtool check rules para detectar erros antes do deploy. |
| Operação | Versionar configuração e regras em Git | Permite rastreabilidade, revisão por pares e facilidade de rollback. |
| PromQL | Declarar by ou without de forma explícita | Controla quais labels permanecem e evita resultados inesperados. |
| PromQL | Evitar Regex amplas e janelas muito longas em dashboards | Consultas pesadas deixam o servidor lento. Para períodos longos, use recording rules. |
| PromQL | Janela de rate() com no mínimo 4x o scrape_interval | Ex;: [1m] com scrape de 15s. Garante amostras suficientes para um cálculo estável. |
| PromQL | Usar histogram_quantile() sobre rate() dos buckets | Ex.: histogram_quantile(0.95, sum by (le,job) (rate(http_request_duration_seconds_bucket[5m]))). |
| Segurança | Desabilitar APIs administrativas se não forem necessárias | Evite --web.enable-admin-api sem necessidade, pois permite operações destrutivas. |
| Segurança | Evitar dados sensíveis em Labels | E-mails, tokens e dados pessoais em labels ficam aarmazenados e visíveis nas consultas. |
| Segurança | Habilitar TLS e autenticação | Usar web.config.file ou um proxy reverso à frente do Prometheus. |
| Segurança | Não expor Prometheus nem exporters diretamento à internet | Reduz superfície de ataque e evita vazamento de informações do ambiente. | 
| Tipos de Métrica | Alinha os buckets do Histograma aos SLOs | Coloque um bucket exatamente no limite do SLO (ex.: 300 ms), para medir o cumprimento com precisão. |
| Tipos de Métrica | Nunca exibir counters em valor bruto | Usar sempre rate() ou increase(), pois o valor absoluto é pouco informativo. |
| Tipos de Métrica | Preferir Histogram a Summary, para percentis | Histogramas são agregáveis entre instâncias (pods, hosts). Quantis de summary são calculados no cliente e não podem ser agregados. |
| Tipos de Métrica | Usar Counter para valores que só crescem | Exemplo: http_requests_total. O valor zera em reinícios, o que é tratado por rate() e increase(). |
| Tipos de Métrica | Usar Gauge para valores que sobem e descem | Exemplo: memory_usage_bytes, número de conexões ou tamanho de fila. |

<br>

  </div>
  </details>    


</div>
</details>

----

<details>
  <summary><b> 1.2. Dynatrace - Referência: <a href="https://docs.dynatrace.com/docs"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.2.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| ActiveGate | Componente Proxy / Gateway que gerencia comunicação entre OneAgents. |
| API Token | Credencial usada para autenticar chamadas à API REST do Dynatrace, utilizada em integrações e automações. |
| Application Performance Monitoring | Monitoramento focado em desempenho de aplicaçãos, medindo tempo de resposta, erros e throughput. |
| Application Security | Módulo do Dynatrace para detecção de vulnerabilidades em tempo de execução (runtime). |
| Baseline | Padrão de comportamento "normal" de uma métrica, aprendido automaticamente pela Davis AI ao longo do tempo. |
| Business Analytics | Transformação de dados de negócio capturados em transações, em métricas e dashboards de negócio. |
| Cloud Automation | Recurso que permite orquestrar pipelines de CD com validação automática de qualidade e desempenho (SLOs), usando dados do Dynatrace. |
| Davis AI | Motor de I.A causal do Dyna, usado para detecção automática de anomalias e identifcação de causa raiz. |
| Davis Score | Pontuação de severidade atribuída pela Davis AI a um problema. |
| Dynatrace | Plataforma de observabilidade e segurança, que unifica monitoramento de infra, aplicações, UX e segurança, usando IA para detecção automática de causas raiz. |
| Dynatrace Hub | Catálogo de extensões, integrações e aplicações que podem ser adicionadas ao ambiente Dynatrace. |
| Dynatrace Operator | Operador do Kubernetes usado para implantar e gerenciar componentes do Dynatrace (OneAgent, ActiveGate), em clusters Kubernetes. |
| Dynatrace Query Language (DQL) | Linguagem de consulta usada para analisar dados armazenados no Grail. | 
| Entity | Qualquer componente monitorado e representado no Smartscape. |
| Extension | Pacote de integração que permite o Dynatrace coletar dados de tecnologias adicionais não suportadas nativamente. |
| Grail | Mecanismo de armazenamento e análise de dados (Data Lakehouse) do Dynatrace. |
| Kubernetes Monitoring | Módulo do Dynatrace dedicado ao monitoramento de Clusters Kubernetes, incluindo Pods, Namespaces, Workloads, e Eventos do Cluster. |
| Metric Dimension | Atributo que qualifica uma métrica, permitindo segmentação (Equivalente a labels em outros sistemas). |
| Metric Expiration | Regras de retenção que definem por quanto tempo os dados de métricas ficam disponíveis para consulta. | 
| OneAgent | Agente de software instalado em hosts que coleta dados automaticamente, sem precisar de insturmentação. |
| PurePath | Tecnologia de Rastreamento Distribuído. Caputra o caminho completo de uma transação - do clique ao banco de dados. |
| Real User Monitoring (RUM) | Monitoramento de Usuários Reais, capturando dados de experiência real de navegação. |
| Root Cause Analysis (RCA) | Processo automatizado de identificação de causa raiz de um problema, feito pela Davis AI. |
| Runtime Vulnerability Analytics | Análise contínua de vulnerabilidades em aplicações rodando em produção. |
| Session Replay | Reprodução visual da sessão de um usuário real para diagnóstico de problemas de UX. | 
| Smartscape | Mapa topológico dinâmico e em tempo real que representa dependências entre hosts, processos, serviços e aplicações. |
| Synthetic Monitoring | Simulação de transações e jornadas de usuário a partir de locais predefinidos. |
| Workflow | Automação configurável do Dynatrace que executa ações (notificações, remediações, integrações), em resposta a eventos ou problemas. |

<br>

  </div>
  </details>       
    
  <details>
  <summary> 1.2.2. Boas Práticas </summary>
  <div align="Center">

<br>  

| Objetivo  | Diretriz | Explicação |
|-----------|----------|------------|
| Adoção | Treinamentos e Comunidade Interna. | Gera valor contínuo e autonomia das equipes. |
| Alertas Inteligentes | Confiar na Detecção automática do Davis AI e criar alertas customizados só quando necessário | Menos ruído e menos manutenção. |
| Análise Flexível | Dominar DQL sobre o Grail e salvar consultas reutilizáveis. | Análise de logs, métricas, spans e eventos. | 
| Aprendizado | Usar Dynatrace nos post-mortems e na análise de causas-raiz (Davis RCA). | Melhoria contínua. |
| Confiabilidade | Definir SLIs / SLOs (Disponibilidade, latência, erros) para serviços críticos | Cultura SRE e metas objetivas. |
| Configuração como código | Monaco ou Terraform provider. | Versionamento, revisão e reprodutibilidade. |
| Configuração por Grupo | Hosts groups coerentes com ambiente e aplicação | Permite configurações e atualizações por grupo. |
| Consistência | Documentar convenções de nomes, tags e processos. | Padrão entre equipes. | 
| Controle de Acesso e Visões | Definir estratégia de Management Zones, Segmentos e Políticas de Acesso. | Cada equipe visualiza apenas o que é relevante / adequado. |
| Controle de Custos | Monitorar consumo (Account Management / Usage), e definir orçamentos e alertas de custo. | Evita surpresas na fatura. |
| Controle de Volume | Ajustar taxa de captura de sessões e traces quando fizer sentido. | Reduz volume sem perder visibilidade relevante. | 
| Correlação Logs e Traces | Logs estruturados (JSON) com trace_id e span_id | Correlação direta com traces. |
| Custo de Logs | Filtrar logs de baixo valor (debug, health, checks), antes da ingestão | Reduz custo e ruído. |
| Desempenho da Plataforma | Evitar dashboards com excesso de tiles e consultas pesadas. | Melhor desempenho e legibilidade. |
| Detecção Proativa | Synthetic Monitoring (Browser e HTTP), em jornadas críticas, de várias localidades | Detecta falhas antes dos usuários. | 
| Eliminação de Pontos Cegos | OpenTelemetry para Linguagens / Serviços em OneAgent. | Amplia a cobertura e reduz dependência de instrumentação proprietária. |
| Estabilidade do Agente | Atualização controlada do OneAgent (Janelas e Grupos de Host). | Evita regressões e mantém recursos de segurança em dia. |
| Evitar fadiga de alertas | Perfis de alertas por severidade e por equipe. | Cada equipe recebe só o que é da sua responsabilidade. |
| Evitar Falsos Positivos | Janelas de manutenção em deploys e manutenções planejadas | Evita problemas falsos durante mudanças programadas. |
| Experiência do Usuário | RUM e Session Replay com mascaramento de dados sensíveis | Visão da Experiência Real e Conformidade com a LGPD. |
| Foco no Impacto | Alertas baseados em SLO e burn rate, não só em limites estáticos. | Prioriza o que afeta o usuário. | 
| Governança de Acessos | SSO / SAML, grupos e políticas IAM | Controle centralizado de identidades. |
| Higiene do Ambiente | Revisões periódicas (alertas obsoletos, regras duplicadas, configurações antigas). | Evita acúmulo de dívida técnica. |
| Implantação Eficiente | OneAgent Full-Stack nos hosts críticos e Infrastructure Monitoring onde basta métrica de host. | Equilibra visibilidade e consumo de licença. |
| Instrumentação em K8s | Dynatrace Operator com DynaKube | Instrumentação automática e atualizações gerenciadas. |
| Integração com CI/CD | APIs, Eventos de Deploy, Tags de Versão e Quality Gates. | Detecta Regressões de performance antes de produção. |
| Investigação | Notebooks para troubleshooting e post-mortem. | Documentação reproduzível da análise. | 
| Logs com Contexto | Ingestão via OneAgent / ActiveGate / Otel com regras do OpenPipeline | Controla volume e enriquece com contexto. |
| Menor privilégio | Tokens de API com escopo mínimo, validade e rotação periódica. | Reduz o risco em caso de vazamento. | 
| Metas Realistas | Revisar SLOs periodicamente com as áreas de negócio. | Mantém as metas alinhadas à realidade. | 
| Otimização Contínua | Revisar hosts sem uso, logs excessivos, sessões RUM e monitores sintéticos. | Elimina desperdício de licença. |
| Padronização | Tags e atributos padronizados (Env, team, app, owner, criticality). | Base para alertas, dashboards, SLOs e Custos. |
| Privacidade | Revisar regras de mascaramento (IPs, Cookies, URLs) | Conformidade com LGPD / GDPR. |
| Proteção de Dados | Mascar PII, Tokens e Cartões nos Logs e no RUM | Segurança e conformidade com a LGPD. |
| Redução de MTTR | Workflows (AutomationEngine) para remediação e notificações. | Automatiza respostas e reduz o tempo de resolução. |
| Redução de Ruído | Separar Prod e Não-Prod (Tags, Host Groups ou Ambientes Distintos). | Evita alertas falsos de ambientes de teste. |
| Responsabilização | Definir owners para serviços, alertas e dashboards. | Responsabilidade clara. |
| Resposta a incidentes | Integrar com Slack, Teams, PagerDuty, ServiceNow, Jira e OpsGenie | Automatiza o fluxo de resposta. |
| Retenção e Compliance | Buckets e retenção definidos por tipo de log | Otimiza custo e atende requisitos regulatórios. |
| Segurança de Aplicações | Application Security (Vulnerabilidades em Runtime). | Priorização por exposição real. |
| Segurança de Rede | Usar ActiveGate para isolar tráfego, proxy e redes segmentadas. | Reduz portas abertas e centraliza a saída para a internet. |
| Valor para o Negócio | Conectar Observabilidade a metas de negócio (Conversão, receita, NPS). | Demonstra valor para a liderança. | 
| Visão de Negócio | Business Events (Pedidos, Pagamentos etc.) | Correlaciona performance técnica com Impacto no Negócio. | 
| Visibilidade ponta a ponta | Cobrir RUM, serviços, processos, infraestrutura e logs. | Permite rastrear a jornada completa do usuário. |
| Visões por Público | Dashboards separados para executivo, SRE, Desenvolvedor e Negócio. | Cada público vê o que importa. | 

<br>

  </div>
  </details>          

  <details>
  <summary> 1.2.3. FinOps - Ferramentas e Diretrizes </summary>
  <div align="Center">

<br>

| Ferramenta | Acesso |
|------------|--------|
| Overview / Cost and Usage Analysis | Account Management -> Subscription -> Overview |
| Billing Report | Account Management -> Subscription -> Billing Report |
| Cost Allocation | Account Management -> Subscription -> Cost Management -> Cost Allocation |
| Budget Alerts | Account Management -> Subscription -> Cost Management -> Budget Alerts |
| Cost Monitors | Account Management -> Subscription -> Cost Management -> Cost Monitors |
| Smart Forecast | Account Management (Budget Summary) | 

<br>  

| Objetivo  | Diretriz | Explicação |
|-----------|----------|------------|
| Entender Modelo de Custo | Mapear as métricas de consumo de licenciamento (DPS - Dynatrace Platform Subscription) | O custo é baseado em consumo. |
| Ter Visibilidade de Consumo | Usar o Account Management > Subscription > Cost and Usage e o app Account Management Usage Overview | Permite acompanhar consumo por capability, período e comparar com commit contratado. Fonte oficial para reconciliação com fatura. |
| Alocar Custos (Showback / Chargeback) | Definir estratégia de tags e Cost Allocation por produto, equipe, centro de custo ou ambiente. | Dynatrace permite alocação de uso a centros decusto e produtos via atributos. |
| Padronizar governança de tags | Criar convenção obrigatória de tags / atributos, aplicada via automação. | Tags consistentes são a base de qualquer alocação e análise. Aplicar via OneAgent, Kubernetes labels / annotations e regras de enriquecimento de atributos. |
| Prever e controlar consumo | Configurar Budgets e Alertas de Consumo (Forecast vs Commit). | Notificações ao atingir percentuais do commit, evitam estouro e permitem renegociação antecipada. | 
| Reduzir custo de Logs | Filtrar, descartar e rotear logs na ingestão (OpenPipeline); Evitar ingerir logs de debug e ruído. | Logs costumam ser o maior vetor de crescimento. Descarte de logs sem valor, mascaramento e redução de volume cortam custo de ingest, retain e query. |
| Otimizar Retenção de Dados | Definir buckets com retenção diferente por criticidade e compliance. | Reter por menos tempo dados de baixo valor (Ex.: 10 Dias), e por mais tempo apenas o necessário, como auditoria e segurança. Retenção é cobrada, então cada dia a mais tem impacto. |
| Controlar custo de consultas | Otimizar DQL: Limitando janela de tempo, usar filtros cedo, evitar scans amplos e dashboards pesados. | Query de Logs / Events é cobrada por Gib escaneado. Dashboards com auto-refresh e consultas sem filtro geram consumo recorrente invisível. |
| Dimensionar o Full-Stack Corretamente | Usar Full-Stack apenas onde se precisa de profundidade (APM / Tracing); Usar Infrastructure Monitoring nos demais. | Full-Stack custa mais por GiB de memória do Host. Hosts de banco, middleware simples ou legados podem usar monitoramento de infraestrutura, reduzindo custo. |
| Reduzir desperdício de Hosts | Identificar hosts ociosos, efêmeros ou descomissionados e eliminar OneAgents desnecessários. | Hosts fantasmas, ambientes de teste ligados 24x7, e agentes em máquinas desativadas continuam consumindo. Automatizar Desinstalação no descomissionamento. |
| Otimizar Kubernetes | Monitorar namespaces por necessidade; usar Application-Only / Cloud Native Full-Stack com critério e excluir namespaces irrelevantes. | O consumo em K8s escala com memória de pods / nós. Limitar a injeção a workloads relevantes evita custo em ambientes de baixo valor. | 
| Controlar Traces e Spans | Ajustar Sampling, regras de ingestão e retenção de traces (Grail). | Volume de spans pode crescer muito em microsserviços. Sampling adaptativo e filtros de serviços de baixo valor reduzem Traces Ingest e Retain. |
| Governar Métricas Customizadas | Revisar métricas de alta cardinalidade e dimensões desnecessárias. | Métricas customizadas e de alta cardinalidade elevam consumo. Remover dimensões inúteis e métricas sem uso em dashboards ou alertas. |
| Otimizar Synthetic e RUM | Ajustar frequência, locais e escopo de monitores sintéticos; configurar taxa de capura de sessões RUM | Monitores a cada minuto em muitas localidades custam caro. Calibrar frequência por criticidade e usar session sampling quando aplicável. |
| Otimizar Contrato e Commit | Revisar o histórico de consumo antes da renovação para dimensionar o commit (DPS). | Commit subdimensionado gera overage a taxas on-demand; superdimensionado gera desperdício. Usar consumo real e projeção de crescimento. |
| Negociar com base em Dados | Consolidar relatórios de consumo por capability e apresentar na negociação de taxas e flexibilidade. | Dados sólidos fortalecem a negociação de descontos por volume, rollover e flexibilidade entre capabilities. |
| Estabelecer Unit Economics | Definir métricas como custo de observabilidade por transação, por aplicação ou % de custo de cloud. | Mostra se o gasto cresce de forma proporcional ao negócio. Referência comum: observabilidade entre 5% e 15% do custo de infraestrutura, variando por maturidade. |
| Criar Rotina FinOps | Instituir revisão mensal de Consumo com stakeholders (Engenharia, FinOps, Finanças, SRE). | Cadência regular permite agir sobre anomalias, validar economias e priorizar otimizações. |
| Detectar Anomalias de Custo | Criar dashboards e alertas no próprio Dynatrace sobre consumo de ingestão e uso (via métricas de billing / usage). | Picos súbitos: Como deploy que ativa log verbose, podem ser detectados em horas, não no fim do mês. |
| Gerar Responsabilização | Implementar showback mensal por equipe e, quando maduro, chargeback. | Quando times enxergam seu próprio custo, passam a otimizar. Começar com showback (informativo) antes de cobrar. |
| Promover cultura de custo | Incluir custo de observabilidade em práticas de engenharia (Code Review, Onboarding de Serviços, Definição de SLO). | Evita que cada novo serviço entre com instrumentação e logs sem avaliar custo-benefício. |
| Automatizar Otimização | Usar Dynatrace Workflows / Automation e APIs para aplicar políticass (ex.: desligar monitores fora do horário). | Automação reduz esforço manual e garante consistência das políticas de custo. |
| Avaliar Valor Entregue | Medir ROI: Redução de MTTR, Incidentes Evitados, Consolidação de Ferramentas. | Custo precisa ser comparado ao valor. Consolidar ferramentas legadas pode compensar parte do investimento. | 

<br>

  </div>
  </details>            

</div>
</details>

----

<details>
  <summary><b> 1.3. Splunk - Referência: <a href="https://docs.splunk.com/Documentation"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.3.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Alert | Ação Automatizada disparada quando os resultados de uma pesquisa salva atendem a uma condição definida, podendo enviar e-mail, executar script ou abrir um ticket. | 
| App | Pacote de configurações, dashboards, pesquisas e visualizações voltado a um caso de uso específico. |
| Bucket | DIretório onde o Splunk armazena os dados indexados de um determinado período de tempo, podendo estar nos estados: Hot, Warm, Cold, Frozen ou Thawed. |
| Cluster | Conjunto de instâncias Splunk (Indexers ou Search Heads), trabalhando juntas para prover alta disponibilidade e escalabilidade. |
| Data Model | Estrutura hierárquica de conhecimento que organiza dados em datasets relacionados, usada como Pivot para criar relatórios sem escrever SPL. |
| Dashboard | Interface visual composta por painéis que exibem resultados de pesquisas, gráficos e visualizações. |
| Deployment Server | Componente que gerencia e distribui configurações (apps), para múltiplos forwarders e instâncias Splunk. |
| Event | Um únivo registro de dado indexado pelo Splunk, geralmente correspondendo a uma linha de log com timestamp associado. |
| Event Type | Categorização de Eventos com base em critérios de pesquisa, usada para classificar e organizar dados semelhantes. |
| Field | Par chave-valor extraído de um evento, usado para pesquisa, filtragem e análise. |
| Field Extraction | Processo de identificar e extrair campos a partir do texto bruto de um evento, podendo ser automático (regex) ou definido manualmente. |
| Forwarder | Agente instalado em servidores de origem para coletar e enviar dados a um Indexer, podendo ser Universal Forwarder ou Heavy Forwarder (Com parsing). |
| Index | Repositório onde o SPlunk armazena os dados processados e indexados, permitindo pesquisas rápidas. |
| Indexer | Componente responsável por processar, indexar e armazenar os dados recebidos, tornando-os pesquisáveis. |
| Knowledge Object | Objeto criado pelo usuário para enriquecer dados, incluindo field extractions, event types, tags, lookups e data models. |
| Lookup | Recurso que permite enriquecer eventos com dados externos (Tabelas, CSV, KV Store, Scripts), com base em valores de campos correspondentes. |
| Macro | Bloco de SPL reutilizável definido uma vez e referenciado em múltiplas pesquisas, facilitando manutenção de queries complexas. | 
| Metrics Index | Tipo de Índice otimizado especificamente para armazenar dados de métricas numéricas em alta escala. |
| Machine Learning Toolkit (MLTK) | Aplicativo do Splunk que fornece algoritmos de ML para previsão, detecção de anomalias e clusterização de dados. |
| Panel | Elemento visual individual dentro de um dashboard, contendo uma tabela, gráfico ou visualização baseada em uma pesquisa. |
| Pipeline | Sequência de processamento pela qual os dados passam desde a entrada (input) até a indexação, incluindo parsing, merging e indexação. |
| Pivot | Ferramenta que permite criar relatórios e visualizações a partir de data models, sem necessidade de escrever SPL. |
| Props.conf | Arquivo de configuração que define como os dados são processados durante a ingestão (Parsing, timestamps, line breaking). |
| Report | Pesquisa salva que pode ser executada sob demanda ou agendada, e utilizada em dashboards e alertas. |
| Saved Search | Pesquisa SPL armazenada para reutilização, podendo ser agendada e servir de base para relatórios e alertas. |
| Search Head | Componente responsável por receber pesquisas do usuário, distribuí-las aos indexer e consolidar os resultados. |
| Source | Nome ou caminho de origem de um evento. |
| Sourcetype | Classificação que define o formato dos dados de um evento, determinando como ele será processado e analisado. |
| SPL (Search Processing Language) | Linguagem de pesquisa usada no Splunk para buscar, filtrar, transformar e analisar dados indexados. |
| Splunk | Plataforma de Software para busca, monitoramento, e análise de dados gerados por máquinas em tempo real. |
| Splunkbase | Repositório oficial de Apps e Add-Ons desenvolvidos pela Splunk e pela comunidade. |
| Summary Index | Índice usado para armazenar resultados pré-computados de pesquisas, melhorando desempenho de relatórios recorrentes. |
| Tag | Rótulo aplicado a um campo ou valor de campo para faciliar pesquisas e classificação de eventos relacionados. |
| Timestamp | Marca de tempo associada a cada evento, sendo essencial para ordenação e pesquisa por intervalo de tempo. |
| Transform | Operação de transformação de dados definida em transforms.conf, usada para extração de campos, mascaramento de dados ou roteamento. |
| Universal Forwarder | Versão leve do Forwarder, usada apenas para coletar e encaminhar dados brutos, sem parsing avançado. |
| KV Store | Armazenamento de dados em formato chave-valor (Baseado em MongoDB), usado por apps SPlunk para persistir dados estruturados. |

<br>

  </div>
  </details>        

</div>
</details>

----

<details>
  <summary><b> 1.4. OpenTelemetry - Referência: <a href="https://opentelemetry.io/docs/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.4.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Agent | Componente que roda junto da aplicação ou host para coleta de telemetria localmente, enviando a um coletor ou backend. |
| Aggregation Temporality | Define se os valores de uma métrica são acumulados desde o início (cumulativa) ou apenas desde a última coleta (Delta). |
| API | Interface usada para instrumentar o código. Define como criar spans, métricas e logs, mas não implementa processamento e nem a exportação dos dados. |
| Attribute | Par chave-valor que adiciona contexto a spans, métricas, logs ou recursos. | 
| Backend | Sistema que armazena, consulta e visualiza telemetria (Jaeger, Prometheus, Tempo, Datadog etc.). |
| Baggage | Conjunto de pares chave-valor propagado junto com contexto entre serviços, permmmitindo que informações estejam disponíveis em toda a cadeia de chamadas. |
| Cardinality | Número de combinações únicas de valores de atributos em uma métrica. Se muito alta, aumenta custo e degrada o backend. |
| Collector | Processo independente que recebe, processa e exporta telemetria, desacoplando as aplicações dos backends. |
| Connector | Componente do Collector que funciona como exporter de um pipeline e receiver de outro. |
| Context | Carrega valores com escopo de execução, dentro de um processo. | 
| Contrib | Repositório e distribuição do Collector com componentes mantidos pela comunidade, além dos componentes do núcleo. |
| Counter | Instrumento de métrica que acumula valores crescentes. |
| Exemplar | Amostra de trace associada a um ponto de métrica, permitindo navegar de uma métrica para um trace específico. |
| Exporter | Componente que envia telemetria à um destino, como um Collector ou Backend. |
| Extension | Componente do Collector que oferece funcionalidades auxiliares fora do pipeline de dados, como health check, autenticação e profilling. |
| Gateway | Modo de implantação do Collector em que ele funciona como ponto central que recebe dados de vários serviços ou agentes. |
| Gauge | Instrumento de métrica que registra um valor instantâneo que pode subir ou descer. Como memória ou temperatura. |
| Head-Based Sampling | Amostragem em que a decisão é tomada no início do trace, antes de se saber o resultado completo da requisição. |
| Histogram | Instrumento de métricas que registra a distribuiçao de valores em faixas (buckets), útil para latências e tamanhos de payload. |
| Instrumentation | Adição de código ou bibliotecas para que uma aplicação emita telemetria. |
| Link | Referência de um span a outro span, possivelmente de outro trace. |
| Log Record | Registro de Log no modelo de dados do OpenTelemetry, com timestamp, severidade, corpo, atributos, e ID do traace e do span. |
| Manual Instrumentation | Instrumentação feita diretamente no código com a API do OTel, para capturar lógica específica do negócio. |
| Meter | Objeto usado para criar instrumentos de métrica. |
| Meter Provider | Ponto de entrada do SDK para métricas, responsável por criar meter e configurar a coleta e a exportação. |
| Metric | Medição numérica agregada ao longo do tempo, como taxa de requisições, uso de CPU ou latência. | 
| Observability | Capacidade de entender o estado interno de um sistema a partir dos dados que ele emite. |
| OpenTelemetry | Projeto Open Source da CNCF que define APIs, SDKs, ferramentas e um protocolo padrão para gerar, coletar e exportar telemetria, sem depender do fornecedor. | 
| OTLP (OpenTelemetry Protocol) | Protocolo nativo do OTel para transmissão de traces, métricas e logs, sobre gRPC ou HTTP. |
| Pipeline | Sequência configurada no Collector que liga receiver, processors e exporters para um tipo de sinal. |
| Processor | Componente que transforma, filtra, enriquece ou agrupa telemetria antes da exportação, no SDK ou no Collector. |
| Profiles | Sinal mais recente, ainda em evolução, para dados de profiling contínuo (Como uso de CPU por função). |
| Propagator | Componente que injeta e extrai o contexto em uma requisição ou mensagem, como propagador W3C Trace Context. |
| Receiver | Componente do colecctor que recebe telemetria, seja por Push ou por Pull. | 
| Resource | Conjunto de atributos que descreve a entidade que produz a telemetria, como nome do serviço, versão, host e ambiente. |
| Root Span | Primeiro span de um trace, sem span pai. |
| Sampling | Processo de decisão sobre traces que serão mantidos, para reduzir volume e custo de armazenamento. |
| SDK | Implementação da API que cuida de amostragem, processamento, agregação e exportação dos dados. |
| Semantic Coventions | Nomes e valores padronizados para atributos, spans e métricas, garantindo que dados de diferentes origens tenham o mesmo significado. |
| Severity | Nível de importância de um log (Trace, Debug, Info, Warn, Error, Fatal). |
| Signal | Categoria de telemetria. Os principais são traces, métricas, logs e baggage. |
| Span | Unidade de trabalho dentro de um trace (uma chamada HTTP, uma query ao banco, uma função), com nome, início, duração, atributos, eventos e status. |
| Span Context | Dados imutáveis de um span propagados entre processos: Trace ID, Span ID, Trace Flags e Trace State. |
| Span Event | Registro com data e hora dentro de um span, usado para marcar algo que aconteceu durante a operação, como uma exceção. |
| Span Kind | Tipo do Span, que descreve seu papel na interação: Internal, Server, Client, Producer ou Consumer. |
| Span Status | Resultado da operação: Unset, Ok, ou Error. |
| Tail-Based Sampling | Amostragem em que a decisão é tomada depois que o trace termina, permitindo manter traces com alta latência, erros, etc. Normalmente feita no Collector. |
| Telemetry | Dados emitidos por uma aplicação ou infraestrutura para descrever seu comportamento. | 
| Trace | Registro do caminho completo de uma requisição ao passar por vários serviços, formado por um conjunto de spans. |
| Trace Flags | Indicadores binários do trace, como o flag de "sampled". |
| Trace ID | Identificador único (16 Bytes), compartilhado por todos os spans de um mesmo trace. | 
| Trace State | Campo que carrega informações específicas de fornecedores junto com o contexto do trace, em pares chave-valor definidos pela especificação W3C. |
| Tracer | Objeto usado para criar spans. | 
| Tracer Provider | Ponto de entrada do SDK para traces, responsável por criar Tracers e configurar amostragem, processadores e exporters. |
| Up Down Counter | Instrumento de métrica que acumula valores que podem aumentar ou diminuir, como itens em uma fila. |
| Vendor-Neutral | Característica do OpenTelemetry de funcionar com diferentes backends sem a necessidade de reinstrumentar o código. |
| View | Configuração do SDK que personaliza como uma métrica é agregada, renomeada ou filtrada antes de ser exportada. |
| W3C Trace Context | Padrão do W3C que define os cabeçalhos HTTP traceparent e tracestate, para propagar o contexto de trace entre serviços. | 

  </div>
  </details>        

</div>
</details>

----

<details>
  <summary><b> 1.5. InfluxDB - Referência: <a href="https://docs.influxdata.com/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.5.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Aggregate Function | Função que reduz um conjunto devalores a um só: mean(), sum(), count(), max() |
| Apache Arrow | Formato de dados colunar em memória, usado para processamento rápido de consultas. |
| Apache DataFusion | Motor de Consultas em Rust, baseado em Arrow. Executa as queries SQL e InfluxQL. |
| Apache Parquet | Formato de arquivo colunar e compactado, usado para persistir os Dados. |
| API Token | Credencial de autenticação com permissões de leitura e / ou escrita sobre recursos específicos. |
| Bucket | Local nomeado onde os dados de séries temporais são armazenados, com um retention period associado. |
| Cardinality | Número de valores únicos em um conjunto de dados. |
| Check | Consulta agendada que avalia dados e atribui um status. |
| Chronograf | Interface web de visualização e administração do TICK Stack. |
| CLI | Ferramenta de linha de comando (influx, influxdb3), para gerenciar o banco, escrever e consultar dados. |
| Compactor | Componente que reorganiza e otimiza arquivos parquet para melhor a performance de leitura. |
| Continuous Query (CQ) | Consulta InfluxQL executada automaticamente em intervalos, geralmente para downsampling. |
| Dashboard | Painel com visualizações - gráficos, medidores, tabelas -, de dados do InfluxDB. |
| Database | Contêiner lógico de Dados. |
| Downsampling | Redução da resolução dos dados para economizar armanzemanto e acelerar consultas históricas. |
| Edge Data Replication (EDR) | Replicação de dados de uma instância OSS local para o InfluxDB Cloud. |
| Field | Par chave-valor com os dados medidos. |
| Field Key / Field Value | Nome e valor de um field. |
| Flight SQL | Protocolo para consultar bancos via SQL sobre Arrow Flight, usado como interface de consulta. |
| Flux | Linguagem Funcional de Script e Consulta de Dados. | 
| Garbage Collector | Componenet que remove dados e metadados expirados ou excluídos. |
| Group Key | Lista de Colunas que define quais registros pertencem à mesma tabela de saída em um resultado Flux. |
| Ingester | Componenet que recebe, valida e persiste os dados escritos. |
| InfluxDB IOx | Novo motor de armazenamento, escrito em Rust e baseado em Arrow, DataFusion e Parquet. |
| InfluxDB OSS (Open Source Software) | Versão de código aberto, instalada e gerenciada pelo próprio usuário. |
| InfluxQL | Linguagem de consulta semelhante a SQL. | 
| Kapacitor | Motor de processamento de dados, alertas, e ETL do TICK Stack, com a linguagem TICKscript. | 
| Last Value Cache (LVC) | Cache que guarda os valores mais recentes de séries, acelerando consultas de "último valor". |
| Line Protocol (LP) | Formato de Texto para Escrever Dados. |
| Measurement | Nome que agrupa dados relacionados, análogo a uma tabela. |
| Notebook | Documento interativo na UI que combina consultas, visualizações e anotações. |
| Notification Endpoint / Rule | Destino (Slack, PagerDuty, HTTP), e regra que define quando enviar alertas. |
| Organization (org) | Espaço de trabalho que agrupa usuários, buckets, dashboards e tasks. |
| Pipe-Forward Operation | Operador do Flux que encadeia funções, passando a saída de uma como entrada da próxima. |
| Point | Registro únivo de dados, composto por measurement, tag, set, field set e timestamp. |
| Precision | Granularidade do timestamp: ns, us, ms, s | 
| Processing Engine | Ambiente embutido para rodar plugins em Python. |
| Querier | Component que executa consultas lendo dados do ingester e do object store. | 
| Retention Period | Tempo pela qual os dados são mantidos antes de serem removidos automaticamente. |
| Retention Policy (RP) | Regra que define duração, replicação e shard duration dos dados de um database. |
| Router | Componente que recebe as requisições de escrita e as encaminha aos ingesters. |
| Scraper | Coletor que busca métricas em endpoints Prometheus e as grava no InfluxDB. |
| Series | Conjunto de Point com o mesmo Measurement e tag set. |
| Series Cardinality | Número total de series únicas em um database ou bucket. |
| Shard / Shard Group | Unidade física de armazenamento que contém dados de um intervalo de tempo. |
| SQL | Linguagem padrão de consulta, suportada nativamente. |
| Tag | Par chave-valor indexado, usado para filtrar e agrupar. Valores são sempre strings. |
| Tag Key / Tag Value / Tag Set | Nome da Tag, seu valor e o conjunto de todas as tags de um point. |
| Task | Script Flux agendado, usado para processar dados periodicamente. |
| Telegraf | Agente de Coleta baseado em Plugins, que reune métricas de diversas fontes e as envia ao InfluxDB ou outros destinos. |
| TICK Stack | Conjunto de ferramentas Telegraf, InfluxDB, Chronograf e Kapacitor. |
| Time Series | Sequência de pontos de dados indexados por tempo. |
| Timestamp | Data e hora associada a um point, armazenada em UTC. É a chave primária temporal. |
| TSDB (Time Series Database) | Banco de dados otimizado para dados indexados por tempo. |
| TSI (Time Series Index) | Índice em disco para séries, que permite lidar com alta cardinalidade, sem esgotar a memória. |
| TSM (Time Structured Merge Tree) | Motor de armazenamento em disco otimizado para escrita e compressão séries temporais. |
| Variable | Valor dinâmico usado em queries de dashboards para torná-las reutilizáveis. |
| WAL (Write-Ahead Log) | Log de escritas gravado antes dos dados serem persistidos definitivamente, garantindo durabilidade em caso de falhas. |
| Window | Agrupamento de dados por intervalos de tempo. |  

  </div>
  </details>
  
</div>
</details>    

----

<details>
  <summary><b> 1.6. Datadog - Referência: <a href="https://docs.datadoghq.com/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.6.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Agent | Software instalado em hosts, contêineres ou nós K8s, que coleta métricas, logs e traces e os envia ao Datadog. |
| Anomaly Monitor | Monitor que usa algoritmos estatísticos para detectar comportamento fora do padrão histórico. |
| API Key | Identifica a organização e autoriza o envio de dados pelo Agent. |
| App Key | Autoriza chamadas à API para ler e gerenciar recursos, associada a um usuário. |
| APM (Application Performance Monitoring) | Monitoramento de desempenho de aplicações, com traces distribuídos, mapa de serviços, latência e taxa de erros. |
| Archive | Destino de armazenamento externo (S3, GCS, Azure Blob) para onde logs são enviados, em geral para retenção a longo prazo e baixo custo. |
| Audit Trail | Registro de ações realizadas na conta Datadog, para auditoria e conformidade. |
| Autodiscovery | Mecanismo do Agent que detecta contêineres e serviços em execução e configura automaticamente integrações correspondentes. |
| Cardinality | Número de combinações únicas de tags de uma métrica. |
| CI Visibility | Produto que monitora pipelines de CI/CD, mostrando duração, falhas e testes instáveis (Flaky Tests). |
| Cloud SIEM | Produto de segurança que analisa logs e eventos em tempo real, para detecção de ameaças. |
| Cluster Agent | Versão do Agent para K8s. Coleta metadados e métricas do cluster e atua como proxy entre API do K8s e os Agents dos nós. |
| Composite Monitor | Monitor que combinado outros monitores com operadores lógicos (&&, ||, !). |
| Container Monitoring | Monitoramento de contêineres e orquestradores. Com métricas, logs e visualização em tempo real. |
| Continuous Profiler | Profiler de código em produção que mostra consumo de CPU, memória, e outros recursos por função ou linha. |
| Count | Tipo de métrica que soma o número de ocorrências de um evento, em determinado intervalo de tempo. |
| CSPM (Cloud Security Posture Management) | Produto que verifica configurações de infraestrutura em nuvem, boas práticas e padrões de conformidade. |
| Custom Metric | Métrica enviada pelo usuário, que não faz parte das métricas padrão de uma integração. |
| Dashboard | Painel com widgets que exibem métricas, logs, traces e outros dados em tempo real. |
| DBM (Database Monitoring) | Produto que monitora bancos de dados, com análise de queries, planos de execução e métricas de desempenho. |
| Distribution | Tipo de métrica que agrega valores de vários hosts no servidor do Datadog, permitindo calcular percentis globais (p50, p95, p99). | 
| DogStatsD | Servidor de métricas, compatível com StatsD e com extensões do Datadog, incluído no Agent para receber métricas customizadas por UDP ou Socket Unix. |
| Downtime | Silenciamento programado de notificações de monitores, usado em manutenções e janelas planejadas. |
| Error Tracking | Produto que agrupa erros semelhantes (de APM, logs e RUM), em issues, facilitando priorização e investigação. |
| Event | Registro de algo relevante ocorrido no ambiente (Deploy, alerta, mudança de configuração), que pode ser sobreposto aos gráficos. |
| Exclusion Filter | Regra de um index de logs que descarta uma parte dos logs da indexação, reduzindo custo sem impedir seu uso em métricas ou arquivamento. |
| Facet | Atributo ou tag de logs, spans, ou eventos indexado para filtrar, agrupar e buscar. |
| Flame Graph | Visualização de um trace que mostra spans empilhados, com largura proporcional à duração, para identificar gargalos. |
| Forwarder | Função Lambda do Datadog que envia logs, métricas e trances de serviços AWS, ao Datadog. |
| Gauge | Tipo de métrica que representa o valor de algo em um instante. |
| Host | Máquina física ou virtual monitorada pelo Datadog. 
| Incident Management | Produto para declarar, coordenar e documentar incidentes, com linha de tempo, responsáveis e pós-mortem. |
| Index | Conjunto de logs armazenados e pesquisáveis por um período de retenção definido, com filtros e cota diária configuráveis. |
| Infrastructure Monitoring | Produto que monitora hosts, contêineres, serviços em nuvem e processos, com métricas e mapas de infraestrutura. |
| Integration | Conector pré-configurado paracoletar dados de uma tecnologa ou serviço. |
| Live Tail | Visualização de logs em tempo real, no momento em que chegam ao Datadog. |
| Log Management | Produto para coletar, processar, pesquisar, analisar e arquivar logs. |
| Log Pipeline | Sequência de processors aplicada aos logs que chegam, para extrair atributos, emapear campos e enriquecer dados. |
| Logging without Limits | Abordagem que separa ingestão de indexação: todos os logs podem ser ingeridos e processados, e apenas parte deles é indexada. |
| Measure | Atributo numérico de um log ou span usado em cálculos e agregações, como duração ou tamanho. |
| Metric | Valor numérico medido ao longo do tempo, identificado por nome e tags. |
| Metrics without Limits | Recurso que permite escolher quais tags e agregações de uma métrica serão indexadas e consultáveis, controlando custo e cardinalidade. |
| Monitor | Verificação contínua de métricas, logs, traces e outros dados que gera alertas ao ultrapassar limites ou detectar condições definidas. |
| Network Performance Monitoring (NPM) | Produto que mostra tráfego, latência e falhas de conexão entre hosts, contêineres, serviços e zonas de disponibilidade. |
| Notebook | Documento colaborativo que mistura gráficos, texto e consultas, usado em investigações, pós-mortems e análises. |
| Observability Pipelines | Produto para coletar, transformar, filtrar e rotear logs e métricas entre origens e destinos antes de chegarem ao Datadog ou a outras ferramentas. |
| OpenTelemetry (OTel) | Padrão aberto de instrumentação para gerar traces, métricas e logs, com suporte no Datadog. |
| Rehydration | Reindexação de logs arquivados para torná-los pesquisáveis novamente no Datadog. |
| Retention Filter | Regra que define quais spans são mantidos pelo período de retenção de traces, além do padrão. |
| RUM (Real User Monitoring) | Produto que mede a experiência de usuários reais em aplicações web e mobile, com sessões, carregamento de páginas e erros no cliente. |
| Sampling | Seleção de uma fração dos traces ou logs para reduzir volume e custo. No APM, é controlada pelas regras de ingestão. |
| Sensitive Data Scanner | Recurso que detecta e mascara dados sensíveis em logs, spans e eventos. |
| Serverless Monitoring | Monitoramento de funções serverless, com métricas, traces e logs. |
| Service | Unidade lógica de uma aplicação, que gera traces e métricas, identificada pela tag Service. |
| Software Catalog | Catálogo de serviços e dependências, com responsáveis, documentação e saúde. Antes era chamado de Service Catalog. |
| Span | Unidade de trabalho dentro de um trace, com início, duração e metadados. |
| Synthetic Monitoring | Produto que simula acessos de usuários e chamadas de API a partir de várias localidades, para testar disponibilidade e desempenho. |
| Tag | Par chave:valor associado a métricas, logs e traces, usado para filtrar, agrupar e correlacionar dados. |
| Template Variable | Variáavel de Dashboard que permite filtrar todos os widgets ao mesmo tempo. |
| Trace | Conjunto de spans que descreve o caminho de uma requisição por vários serviços. | 
| Universal Service Tagging | Padrão que usa as tags env, service e version em todos os tipos de dado, para correlacionar métricas, logs e traces. |
| Universal Service Monitoring (USM) | Produto que fornece visibilidade de serviços sem instrumentar código, usando o Agent e eBPF. |
| Watchdog | Recurso de detecção automática de anomalias e problemas de desempenho, sem necessidade de configuração de monitores. |
| Widget | Bloco individual de um dashboard. |
| Workflow Automation | Reecurso para criar fluxos automatizados que reagem a alertas e eventos, executando ações no Datadog e em ferramentas externas. | 

  </div>
  </details>
  
</div>
</details>  
  
----

<details>
  <summary><b> 1.7. New Relic - Referência: <a href="https://docs.newrelic.com/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.7.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Account | Unidade onde os dados de telemetria são armazenados e cobrados. Pode estar agrupada em uma organization, com várias contas e usuários. |
| Alert Condition | Regra que define quando um alerta deve estar aberto. Pode ser limite estático, baseline ou anomaly detection. |
| Alert Policy | Agrupamento de alert conditions, usado para organizar alertas por equipe ou serviço. |
| Anomaly Detection | Tipo de condição que usa algoritmos para detectar desvios do comportamento esperado de uma métrica, sem limite fixo. |
| Apdex | Índice (0 a 1), que mede a satisfalção do usuário com o tempo de resposta, com base em um tempo limite T definido: satisfied, tolerating ou frustrated. |
| Applied Intelligence (AI) | Conjunto de recursos de IA para correlacionar, priorizar e reduzir o ruído de alertas, incluindo detecção de anomalias e agrupamento de incidentes. |
| Attribute | Par chave-valor associado a um evento, métrica, log ou span, usado para filtrar e agrupar em consultas NRQL. |
| Baseline Condition | Condição de alerta que compara o valor atual com o comportamento histórico da métrica, considerando sazonalidade. |
| Browser Monitoring | Produto que mede o desempenho de páginas web no navegador do usuário (RUM), incluindo carregamento, erros de javascript e chamadas AJAX. |
| Change Tracking | Registro de mudanças exibidos sobre os gráficos, para correlacionar mudanças com problemas. |
| Cloud Integration | Integração que coleta métricas e metadados de provedores de nuvem sem instalar agente. |
| Core Web Vitals | Métricas do Google de experiência de página (LCP, INP,CLS) coletadas pelo browser monitoring. | 
| Custom Event / Custom Attribute | Evento ou atributo definido pelo usuário, enviado por agente ou API para registrar dados específicos do negócio. |
| Dashboard | Painel de gráficos, tabela e métricas, alimentado por consultas NRQL. |
| Data Retention | Período em que os dados ficam armazenados e consultáveis, variando por tipo de dado e contrato. |
| Deployment Marker | Marcador de um deploy, exibido nos gráficos para relacionar mudanças de desempenho a versões publicadas. |
| Destination | Configuração de destino das notificações em um workflow (e-mail, Slack, PagerDuty, Webhook.). |
| Dimensional Metrics | Métricas com nome, valor e atributos (dimensões), enviadas via MetricAPI, OpenTelemetry ou Prometheus. | 
| Distributed Tracing | Rastreamento de uma requisição através de vários serviços, mostrando o caminho completo e onde está a latência. |
| Drop Rule | Regra que descarta dados antes do armazenamento, para reduzir volume e custo de ingestão. |
| Entity | Qualquer elemento monitorado. |
| Entity GUID | Identificador único global de um entity, usado em APIs e no NerdGraph. |
| Errors Inbox | Caixa de entrada que agrupa erros semelhantes para triagem e atribuição. |
| Event | Registro de algo ocorrido em um instante, com atributos. | Um dos tipos de dado do New Relic, junto de métricas, logs e traces (MELT). |
| Facet | Cláusula do NRQL que agrupa os resultados por um atributo. |
| Flex | Integração flexível da insfrastructure agent, que coleta métricas de qualquer fonte de comandos, arquivos ou APIs, sem código. |
| Golden Signals | Quatro sinais-chave de saúde de um serviço: latêncioa, tráfego, erros e saturação. |
| Incident / Issue | Incident é uma ocorrência individual de violação de uma condição. Issue é o agrupamento de incidentes relacionados, que dispara as notificações. |
| Infinite Tracing | Amostragem de traces feita no servidor, que analisa 100% dos spans e retém os mais relevantes (erros e lentos). |
| Infrastructure Agent | Agente que coleta métricas e eventos de hosts e contêineres (CPU, memória, disco, rede, processos). | 
| Ingest | Dados enviados ao New Relic, por agentes, integrações ou APIs. A cobrança costuma ser baseada no volume ingerido. (GB). |
| Instrumentation | Adição de código ou agente  a uma aplicação para gerar telemetria, de forma automática ou manual. |
| Key Transaction | Transação de negócio importante, monitorada separadamente, com métricas e alertas próprios. |
| Kubernetes Cluster Explorer | Visualização interativa de clusters Kubernetes, com nós, pods, contêineres e saúde de cada elemento. | 
| License Key | Chave que autentica os agentes e associa os dados enviados a uma conta. | Também chamada de ingest key - license. |
| Log Management | Produto para coletar, pesquisar, analisar e correlacionar logs com os demais dados de telemetria. |
| Logs in Context | Recurso que associa logs a traces, erros e entidades, permitindo ir de um erro direto aos logs relacionados. |
| Loss of Signal | Configuração que dispara um alerta quando uma entidade para de enviar dados por um período definido. |
| Metric | Valor nuimérico medido ao longo do tempo, identificado por nome e atributos. |
| Mobile Monitoring | Produto que monitora apps iOS e Android, com crashes, desempenho de requisições e sessões. |
| Muting Rule | Regra que suprime notificações de alerta em condições definidas, como janelas de manutenção. | 
| NerdGraph | API GraphQL do New Relic, usada para consultar dados e gerenciar contas, alertas, dashboards e entidades. |
| Nerdlet / Netdpack | Nerdlet é um componente de interface construído com React. Nerdpack é o pacote que reúne nerdlets e origina aplicações customizadas. |
| NerdStorage | Armazenamento chave-valor que permite às aplicações customizadas guardar dados de usuário, entidade ou conta. |
| Network Performance Monitoring (NPM) | Produto que monitora dispositivos e tráfego de rede (via SNMP e Fluxos), com latência e utilização. |
| New Relic One (NR1) | Nome da Platforma e da interface unificada do New Relic, que reúne todos os produtos. |
| NRDB (Mew Reçoc Database) | Banco de dados de telemetria do New Relic, onde ficam armazenados e são consultados métricas, eventos, logs e traces. |
| NRQL (New Relic Query Language) | Linguagem de consulta semelhante a SQL, usada em dashboards, alertas e APIs. |
| On-Host Integration | Integração instalada junto ao agente de infraestrutura para coletar métricas de serviços, como MySQL, NGINX, Redis e Kafka. |
| OpenTelemetry | Padrão aberto de instrumentação e protocolo (OTLP), para enviar traces, métricas e logs ao New Relic. |
| Pipeline Control | Conjunto de recursos para filtrar, transformar e reduzir dados antes ou durante a ingestão, como as drop rules. |
| Pixie | Tecnologia de observabilidade para Kubernetes que usa eBPF, para coletar telemetria sem alterar o código das aplicações. |
| Private Location | Local privado, hospedado pelo cliente, de onde monitores sintéticos testam recursos internos e não acessíveis pela internet. |
| Query Builder | Editor de consultas NRQL na interface, com sugestão de sintaxe, visualização e criação de gráficos. |
| Scorecard | Painel que mede a aderência de serviços a regras de boas práticas. |
| Service Levels | Recurso para definir e acompanhar SLIs e SLOs de serviços, como error budget. | 
| Service Map | Mapa visual de dependências entre aplicações, serviços e banco de dados. |
| Session Replay | Reprodução gravada da sessão do usuário no navegador, para entender o contexto de erros e problemas de usabilidade. |
| Span | Unidade de trabalho dentro de um trace, com início, duração e atributos. |
| Synthtetic Monitoring | Produto que simula acessos e chamadas de API de várias localidades, usando monitores de tipo ping, navegador, script e API. |
| Tag | Par chave-valor associado a uma entidade, usado para organizar, filtrar e buscar. |
| Telemetry Data Platform | Parte da plataforma que armazena e consulta métricas, eventos, logs e traces. |
| Throughput | Quantidade de requisições ou transações processadas por unidade de tempo. |
| Trace | Conjunto de spans que descreve o caminho de uma requisição por vários serviços. |
| Transaction | Unidade de trabalho de uma aplicação, normalmente uma requisição web ou tarefa em segundo plano. |
| User Key | Chave pessoal usada para autenticar chamadas ao NerdGraph e a APIs de Gerenciamento, associada a um usuário. |
| Vulnerability Management | Produto que identifica vulnerabilidades em dependências e bibliotecas de aplicações em execução. |
| Workflow | Cofiguração que define quais issues geram notificações, para quais destinations e com qual conteúdo. |
| Workload | Agrupamento lógico de entidades, com visão consolidade de saúde e desempenho. | 

  </div>
  </details>    

</div>
</details>

----

<details>
  <summary><b> 1.8. Elasticsearch - Referência: <a href="https://www.elastic.co/docs"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 1.8.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| Aggregation | Operação que calcula métricas, estatísticas ou agrupamentos sobre os documentos de uma busca. |
| Alias | Nome alternativo que aponta para um ou mais índices. |
| Analyzer | Conjunto de character filters, um tokenizer e token filters, que processa o texto na indexação e na busca. |
| Beats | Família de agentes leves de coleta, que enviam dados ao Elasticsearch ou ao Logstash. |
| BM25 | Algoritmo de relevância usado por padrão para calcular o score de documentos em buscas de texto. |
| Bool Query | Consulta que combina outras com as cláusulas must, should, must_not e filter. |
| Bucket Aggregation | Agregação que agrupa documentos em "baldes". |
| Bulk API | API que executa várias operações de indexação, atualização ou exclusão em uma única requisição, melhorando a performance. |
| Cluster | Conjunto de um ou mais nodes que armazena os dados e oferece indexação e busca. |
| Cluster State | Metadados do Cluster, mantidos pelo nó mestre e replicados entre os nós. |
| Coordinating Node | Nó que recebe a requisição do cliente, distribui para os shards relevantes e consolida os resultados. |
| Cross Cluster Replication (CCR) | Replicação de índices de um cluster para outro, usada em recuperação de desastres e proximidade geográfica. |
| Cross-Cluster Search (CCS) | Busca que consulta índices de vários clusters em uma única requisição. |
| Dashboard | Painel de visualizações no Kibana, alimentado por consultas ao Elasticsearch. |
| Data Stream | Abstração para dados de séries temporais append-only, composta por vários backing indices gerenciados automaticamente. | 
| Data Tier | Camada de armazenamento por temperatura do dado: hot, warm, cold e frozen. |
| Dense Vector | Tipo de campo que armazena vetores numéricos, usado em busca vetorial e semântica. |
| Discovery | Processo pelo qual os nós se encontram e formam um cluster. |
| Document | Unidade básica de dados do Elasticsearch, representada em JSON e armazenada em um índice. |
| DSL (Query DSL) | Linguagem de consulta baseada em JSON, usada para definir buscas e filtros. |
| EQL (Event Query Language) | Linguagem para consultar eventos e detectar sequências, muito usada em segurança. |
| ECS (Elastic Common Schema) | Especificação de nomes e tipos de campos para padronizar logs, métricas e eventos. |
| Elastic Agent | Agente único que coleta logs, métricas e dados de segurança, gerenciado de forma centralizada pelo Fleet. |
| Elastic Cloud | Serviço gerenciado do Elasticsearch, hospedado pela Elastic. |
| ELK Stack | Conjunto de Elasticsearch, Logstash e Kibana. Com os Beats, passou a ser chamado de Elastic Stack. | 
| Enrich Processor | Processador de ingest pipeline que acrescenta dados de outro índice aos documentos durante a indexação. |
| Field | Par chave-valor dentro de um documento, com tipo definido no mapping. |
| Field Data | Estrutura em memória usada para ordenar e agregar em campos text. Costuma ser evitada em favor de doc values. |
| Filter Context | Contexto de consulta que apenas inclui ou exclui documentos, sem calcular score, e permite cache. |
| Fleet | Interface do Kibana para gerenciar Elastic Agents e suas políticas de forma central. |
| Force Merge | Operação que reduz o número de segments de um  índice, normalmente aplicada a índices que não recebem mais escrita. |
| Frozen Tier | Camada de menor custo, que usa searchable snapshots para manter grandes volumes de dados pesquisáveis. |
| Fuzzy Query | Consulta que tolera erros de digitação, com base na distância de edição. |
| Highlighting | Recurso que destaca os trechos do texto que correspondem à busca. |
| Hot-Warm-Cold Architecture | Arquitetura que distribui os dados em camadas de acordo com idade e frequência de acesso, equilibrando custo e desempenho. |
| ILM (Index Lifecycle Management) | Política que automatiza o ciclo de vida de índices por fases (hot, warm, cold, frozen e delete), com ações como rollover e shrink. |
| Index | Coleção de documentos com características semelhantes, análoga a uma tabela ou banco de dados lógico. |
| Index Template | Modelo que aplica automaticamente settings, mappings e aliases a novos índices, cujo nome corresponda a um padrão. |
| Indexing | Processo de armazenar um documento e torná-lo pesquisável. |
| Ingest Node | Nó que executa ingest pipelines antes da indexação. |
| Ingest Pipeline | Sequência de processors (grok, rename, geopip, date etc.), que transforma documentos antes de indexá-los. |
| Inverted Index | Estrutura que mapeia cada termo aos documentos em que ele aparece, base da busca de texto completo. | 
| Kibana | Interface web para explorar dados, criar visualizações, dashboards e administrar o cluster. |
| KNN (k-nearest neighbors) | Busca dos k vetores mais próximos de um vetor de consulta, usada em busca semântica. |
| Logstash | Pipeline de processamento de dados que ingere, transforma e envia dados para o Elasticsearch e outros destinos. |
| Lucene (Apache Lucene) | Biblioteca de busca em Java sobre a qual o Elasticsearch é construído. Cada shard é um índice Lucene. |
| Mapping | Definição de como os campos de um índice são armazenados e indexados (tipos, analyzers etc.). |
| Master Node | Nó eleito responsável por gerenciar o cluster state (Criar e excluir índices, alocar shards). Em versões recentes, aparece como master eligible. |
| Match Query | Consulta de texto completo que analisa o termo buscado e procura correspondências no campo. |
| Metric Aggregation | Agregação que calcula valores numéricos sobre um campo (ex.: avg, sum, min, max, cardinality). |
| ML (Machine Learning) | Recursos do Elastic Stack para detecção de anomalias, classificação e regressão sobre os dados. | 
| Node | Instância do Elastisearch em execução, que faz parte de um cluster. |
| Node Roles | Funções de um nó: master, data, ingest, ml, remote_cluster_client, entre outras. |
| Painless | Linguagem de script segura e rápida do Elasticsearch, usada em scripts de consulta, atualização e ingestão. |
| Pipeline Aggregation | Agregação que opera sobre o resultado de outras agregações. |
| Primary Shard | Shard principal que recebe primeiro as operações de escrita. O número é definido na criação do índice. |
| Query Context | Contexto em que a consulta calcula o quão bem cada documento corresponde, gerando um score. |
| Query String Query | Consulta que interpreta uma sintaxe de texto livre, com operadores AND, OR e Curingas. |
| Reindex | Cópia de documentos de um índice para outro, usada para mudar mappings ou migrar dados. |
| Relevance (Score) | Pontuação que indica o quão bem um documento corresponde à consult (_score). |
| Replica Shard | Cópia de um primary shard, que oferece tolerância a falhas e escala leituras. |
| Rollover | Criação de um novo índice quando o atual atinge uma condição (tamanho, idade ou quantidade de documentos). |
| Rollup / Downsampling | Redução da resolução de dados antigos de séries temporais, economizando espaço. |
| Runtime Field | Campo calculado em tempo de consulta, sem ser indexado, por meio de scripts. |
| Scroll / Search After | Mecanismos de paginação profunda: scroll para exportar grandes volumes e search_after para paginar com custo menor. |
| Searchable Snapshot | Snapshot montado como índice pesquisável, sem precisar de cópias completas nos nós. |
| Seacurity (RBAC) | Recursos de autenticação, autorização por papéis, TLS e auditoria. |
| Segment | Arquivo imutável de um índice Lucene dentro de um shard, que é combinado em segmentos maiores por merge. |
| Semantic Search | Busca baseada em significado, que usa embeddings e vetores, em vez de apenas correspondência de palavras. |
| Shard | Fração de um índice, que permite distribuir dados e processamento entre os nós. Cada shard é um índice Lucene independente. |
| Shrink / Split | Operações que reduzem ou aumentam o número de primary shards de um índice. |
| Snapshot | Backup de índices ou do cluster, salvo em um repositório (S3, GCS, Azure, Sistema de Arquivos). |
| SLM (Snapshot Lifecycle Management) | Política que agenda a criação e a retenção de snapshots. |
| Term Query | Consulta de correspondência exata, sem análise do termo, adequada para campos keyword. | 
| Text vs Keyword | Text é analisado para busca de texto completo. Keyword é guardado inteiro, para filtros, odernação e agregações. |
| Token / Tokenizer | Token é cada termo gerado pela análise do texto. O tokenizer é o componente que divide o texto em tokens. |
| Transform | Recurso que converte índices em formatos resumidos (pivot) ou mantém o dado mais recente por entidade. | 
| Watcher | Recurso de alertas e automação, que executa ações quando uma condição, avaliada por consulta, é atendida. |
| Write-Ahead log (WAL - translog) | Log de transações que registra operações ainda não persistidas em segmentos, protegendo contra perda de dados em falhas. | 

  </div>
  </details>    

</div>
</details>


</div>
</details>

</div>
</details>

----

<details>
  <summary><b> 2. CI / CD </b></summary>
  <div align="left">

<br>

<details>
  <summary><b> 2.1. ArgoCD - Referência: <a href="https://argo-cd.readthedocs.io/en/stable/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 2.1.1. Glossário </summary>
  <div align="Center">

<br>  

| Termo | Descrição |
|-------|-----------|
| App of Apps | Padrão onde uma Application aponta para um repositório que contém outras Applications, permitindo gerenciamento e provisionamento a partir de um único ponto de entrada. |
| Application | CRD que representa uma instância implantada: Liga uma origem a um destino - Source -> Cluster / Namespace. | 
| Application Controller | Componente que monitora aplicações, compara o "Live State" com o "Desired State", executando o Sync. |
| ApplicationSet | CRD e Controller que geram várias Applications a partir de um Template e de Generatores (App por Cluster ou por pasta do Git.) |
| AppProject / Project | Agrupamento lógico de aplicações com restrições: repositórios de origem permitidos, destinos, tipos de recursos e papéis de acesso. |
| Argo CD Image Updater | Ferramenta complementar que detecta novas versões de imagens de contêiner e atualiza as aplicações automaticamente. |
| Argo Rollouts | Projeto irmão para Progressive Delivery (Canary, Blue / Green), que se integra ao ArgoCD. |
| Auto-Sync (Automated Sync) | Política que aplica automaticamente no cluster as mudanças detectadas no Git, sem ação manual. |
| CLI (argocd) | Ferramenta de linha de comando para gerenciamento de aplicações, projeetos, clusters, repositórios e contas. | 
| Cluster | Cluster Kubernetes registrado no ArgoCD como destino de Deploy. |
| ConfigMap (argocd-cm, argocd-rbac-cm) | Objetos de configuração do ArgoCD: argocd-cm guarda ajustes gerais e o argocd-rbac-cm define as políticas de RBAC. |
| Config Management Plugin (CMP) | Mecanismo para gerar manifestos com ferramentas personalizadas, além de Helm, Kustomize e Jsonnet. |
| CRD (Custom Resource Definition) | Recurso do Kubernetes que estende a API com novos tipos de objeto. Os principais são: Application, ApplicationSet e AppProject. |
| Declarative Setup | Configuração do Próprio ArgoCD definida como manifestos YAML versionados. |
| Degraded | Status de Saúde que indica falha em um recurso. |
| Desired State / Target State | Estado Desejado, definido pelos manifestos no Git. |
| Dex | Provedor de Identidade OIDC embutido, usado para integrar Single Sign On com provedores externos (GitHub, LDAP, SAML etc.). |
| Diff | Comparação entre Desired State e o Live State, que determina se a aplicação está OutOfSync. |
| Drift | Divergência do Cluster em relação ao Git, geralmente causada por alterações manuais. |
| Finalizer | Marcador (resources-finalizer.argocd.argoproj.io) que faz o ArgoCD remover os recursos gerenciados ao excluir a Application (Cascading Delete). |
| Generator | Componente do ApplicationSet que produz os parâmetros usados no template. Tipos comuns: List, Cluster, Git, Matrix, Merge, Pull Request e SCM Provider. |
| Git Repository | Fonte da verdade do GitOps, onde ficam os manifestos (ou charts), que descrevem o estado desejado. |
| GitOps | Prática em que o Git é a fonte única da verdade da infraestrutura e das aplicações, e um agente mantém o cluster sincronizado com ele. |
| Health Status | Estado de saúde de um recurso ou aplicação: PreSync, Sync, PostSync, SyncFail e PostDelete. |
| Helm | Gerenciador de pacotes (charts) do Kubernetes, suportado nativamente como ferramenta de renderização de manifestos. |
| Hook (Resource Hook) | Recurso executado em fases específicas do Sync: PreSync, Sync, PostSync, SyncFail e PostDelete. |
| ignoreDifferences | Configuração que faz o ArgoCD ignorar campos específicos na comparação. |
| In-cluster | Destino que representa o mesmo cluster em que o ArgoCD está instalado. |
| Jsonnet | Linguagem de Templates de Dados, Suportada para Gerar Manifestos. |
| Kustomize | Ferramenta de cusomização de manifestos por camadas (bases e overlays), suportada nativamente. |
| Live State | Estado real dos recursos no cluster naquele momento. |
| Multi-Source Application | Application que combina mais de uma origem (chart helm de um repositório e values de outro). |
| Notification Controller | Componente que envia notificações com base em eventos das aplicações. |
| Orphaned Resources | Recursos existentes no namespace de destino que não são gerenciador por nenhuma Applicaation; o ArgoCD pode monitorá-los e alertar. |
| OutOfSync | Status de Sync indicando que o live state difere do Desire State. |
| Progressive Syncs | Recurso do ApplicationSet para implantar as aplicações geradas de forma escalonada, em etapas. |
| Prune | Remoção de recursos do cluster que deixaram de existir no Git. | 
| RBAC | Controle de acesso baseado em papéis ArgoCD, que define quem pode ver, sincronizar ou alterar recursos. |
| Redis | Cache usado internamente para armazenar estado e acelerar as operações. |
| Refresh | Nova comparação entre Git e Cluster. Um hard refresh ignora o Cache de Manifestos. |
| Repo Server | Componente que clona os repositórios e renderiza os manifestos (Helm, Kustomize, Jsonnet, CMP). |
| Resource Tracking | Método usado para identificar quais recursos pertencem a qual aplicação (por label, annotation ou ambos). |
| Retry | Política de novas tentativas de sync em caso de falha, com backoff configurável. |
| Rollback | Retorno da aplicação a uma revisão anterior do histórico de Sync. |
| Self-Heal | Opção da política automática que reverte alterações manuais feitas no cluster, restaurando o estado do Git. |
| Server (API Server) | Componente que expõe a API, a interface web e o acesso pela CLI, além de tratar autenticação e autorização. | 
| Sharding | Distribuição das aplicações entre várias réplicas do Application Controller para escalar o gerenciamento de muitos clusters. | 
| SSO | Login Único, configurado via Dex ou diretamente com um provedor OIDC. | 
| Sync | Processo de Aplicar no Cluster o estado desejado definido no Git. | 
| Sync Options | Opções que ajustam o comportamento do syc. |
| Sync Policy | Define se o Sync é manual ou automático, com mais opções. |
| Sync Status | Indica se a aplicação está Synced, OutOfSync ou Unknown. |
| Sync Wave | Ordem de aplicação dos recursos, definida pela annotation. | 
| Sync Window | Janela de tempo que permite ou bloqueia a execução de syncs. |
| targetRevision | Branch, tag ou commit do Git (ou versão do chart), que a aplicação deve acompanhar. |
| Webhook | Notificação enviada pelo provedor Git ao ArgoCD a cada push, para acionar o refresh sem esperar o polling. | 
 
  </div>
  </details>      

</div>
</details>  

</div>
</details>

----

<details>
  <summary><b> 3. Containers / Orquestração de Containers </b></summary>
  <div align="left">

<br>

<details>
  <summary><b> 3.1. Docker - Referência: <a href="https://docs.docker.com/c/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 3.1.1. Glossário </summary>
  <div align="Center">

<br>  

| Nome  | Descrição |
|-------|-----------|
| Base Image | Imagem inicial sobre a qual outra é construída, definida pela instrução "FROM". |
| BuildKit | Motor de Build do Docker. Padrão nas versões recentes. |
| Build args (ARG) | Variáveis disponíveis durante o build da imagem. Não persistem no contêiner em execução. |
| Build Cache | Camadas reaproveitadas de builds anteriores quando as instruções e os arquivos não mudaram, acelerando novos builds. |
| Build Context | Conjunto de arquivos enviados ao Docker no momento do Build - Diretório indicado no comando "docker build". |
| Buildx | Plugin da CLI que expõe os recursos do BuildKit, como builds multiplataforma, builders customizados, etc. |
| cgroups (Control Groups) | Recurso do Kernel Linux que limita e contabiliza o uso de CPU, memória, I/O e rede por processo. Usado para limitar os contêineres. |
| CLI (Docker) | Ferramenta de linha de comando que se comunica com o Docker daemon, para gerenciamento de imagens, contêineres, redes e volumes. |
| CMD | Instrução do Dockerfile que define o comando padrão do contêiner. Pode ser sobrescrita ao executar "docker run". |
| Compose | Ferramenta para definir e executar aplicações com vários contêineres a partir de um arquivo YAML. |
| Container | Instância em execução de uma imagem, isolada por namespaces e limitada por cgroups, compartilhando o kernel do host. |
| COPY / ADD | Instruções do Dockerfile que copiam arquivos para a imagem. ADD também extrai arquivos compactados e aceita URLS, COPY normalmente é preferido. |
| Dangling Image | Imagem sem tag e sem referência por outra imagem (Aparece como <none>), geralmente sobra de builds. Pode ser removida com "docker image prune". |
| Docker Desktop | Aplicativo para Windows, macOS e Linux que reúne Docker Engine, CLI, Compose, Kubernetes e interface gráfica. |
| Docker Engine | Tecnologia central do Docker, composta pelo daemon, a API REST e a CLI, responsável por criar e executar contêineres. |
| Docker Hub | Registro público padrão do Docker, para publicar e baixar imagens, com repositórios públicos e privados. |
| Docker Scout | Ferramenta que analisa imagens, identifica vulnerabilidades (CVEs) e gera recomendações de correção. |
| Dockerfile | Arquivo de texto com as instruções para construir uma imagem (FROM, RUN, COPY, CMD etc.). |
| dockerd (Docker Daemon) | Processo em sgundo plano que escuta a API do Docker e gerencia imagens, contêineres, redes e volumes. |
| .dockerignore | Arquivo que lista o que deve ser excluído do build context, reduzindo o tamanho e o tempo de build. |
| ENTRYPOINT | Instrução do Dockerfile que define o executável principal do contêiner. |
| ENV | Instrução do Dockerfile que define variáveis de ambiente, disponíveis no build e no contêiner em execução. |
| EXPOSE | Instrução que documenta a porta em que o contêiner escuta. Não publica a porta no host. |
| Healthcheck | Verificação periódica, que testa se o contêiner está funcionando, macando-o como "healthy" ou "unhealthy". |
| Host | Máquina onde o Docker Engine está sendo executado. |
| Image | Modelo imutável, cposto por camadas de somente leitura, que contém o código, as dependências e a configuração para criar contêineres. |
| Image Digest | Hash SHA-256 que identifica de forma única e imutável uma imagem. |
| Image Layer | Cada camada de somente leitura da imagem, gerada por uma instrução Dockerfile e compartilhada entre imagens para economizar espaço. |
| Init (--init) | Processo mínimo que roda como PID 1 no contêiner, tratando sinais e eliminando processos zumbis. |
| Inspect | Comando (docker inspect) que retorna em JSON os detalhes de baixo nível de contêineres, imagens, redes e volumes. |
| Label | Metadado em formato chave-valor, aplicando a imagens, contêineres, redes e volumes, usado para organização e automação. |
| Layer Caching | Reaproveitamento de camadas já existentes no build. Ordenar as instruções das menos para as mais mutáveis maximiza o uso do cache. |
| Link / Legacy Links | Mecanismo antigo para conectar contêineres. Foi substituído por redes definidas pelo usuário, com resolução de nomes por DNS. | 
| Manifest / Manifest List | Descrição de uma imagem (Camadas e Configuração). A manifest list (ou image index) agrupa variantes para diferentes arquiteturas sob uma mesma tag. |
| Multi-Arch Image | Imagem publicada para várias arquiteturas, selecionadas automaticamente conforme a plataforma. |
| Multi-Stage Build | Técnica que usa vários FROM em um mesmo Dockerfile, copiando apenas os artefatos finais para a imagem resultatnte, reduzindo seu tamanho. |
| Namespaces | Recurso do kernel Linux que isola recursos como processos, rede, sistema de arquivos, usuários e hostname entre contêineres. |
| Network | Rede virtual que conecta contêineres entre si e com o exterior. Os drivers principais são bridge, host, overlay, macvlan e none. | 
| Network Driver | Componente que implementa o comportamento de uma rede: bridge (padrão em um host), host (usa a rede do host), overlay (entre hosts) e macvlan (endereço MAC próprio). |
| OCI (Open Container Initiative) | Padrão aberto que define os formatos de imagem (Image Spec) e de execução (Runtime Spec), garantindo interoperabilidade entre ferramentas. |
| Orphan Container | Contêiner parado ou fora de uso que continua ocupando espaço, geralmente esquecido. |
| Overlay Network | Rede que conecta contêineres de diferentes hosts, usada pelo Docker Swarm. |
| Overlay 2 | Driver de armazenamento padrão, que empilha camadas de imagem usando OverlayFS e uma camada gravável para o contêiner. |
| Port Mapping (-p) | Publicação de uma porta do contêiner em uma porta do host (ex.: -p 8080:80). |
| Privileged Mode | Modo (--privileged) em que o contêiner recebe quase todas as permissões do host. Deve ser evitado por risco de segurança. |
| Prune | Comandos que removem recursos não utilizados, como contêineres parados, redes, imagens e cache. |
| Pull / Push | Pull baixa a imagem de um registro. Push envia uma imagem à ele. |
| Registry | Serviço que armazena e distribui imagens (Docker Hub, GitHub Container Registry, Amazon ECR, Google Artifact Registry, Harbor). |
| Repository | Conjunto de imagens relacionadas em um registros, diferenciadas por tags. |
| Restart Policy | Política que define se o contêiner reinicia automaticamente: No, On-Failure, Always, Unless-Stopped. |
| Rootless Mode | Modo em que o daemon e os contêineres rodam sem privilégios de root no host, reduzindo o impacto de uma possível invasão. |
| runc | Runtime de baixo nível, compatível com OCI, que de fato cria e executa os contêineres. |
| RUN | Instrução do Dockerfile que executa comandos durante o build e grava o resultado em uma nova camada. |
| Secret | Dado sensível (Senhas, tokens, chaves), fornecido ao Build ou ao contêiner de forma segura, sem ser gravado nas camadas da imagem. |
| Service | No Compose, definição de um contêiner (Imagem, portas, volumes, variáveis). No Swam, definição de uma tarefa distribuída no cluster. |
| Slim / Alpine / Distroless | Variantes de imagens menores. Alpine usa distro mínima. Distroless contém apenas a aplicação e suas dependências, sem shell nem gerenciador de pacotes. |
| Stack | Conjunto de serviços implantado no Docker Swarm a partir de um Compose File (Docker Stack Deploy). |
| Storage Driver | Componente que gerencia como as camadas de imagem e a camada gravável do contêiner são armazenadas. | 
| Tag | Rótulo legível que aponta para uma versão de uma imagen. É mutável, e a tag padrão é latest. |
| tmpfs mount | Montagem em memória RAM, temporária, e que não persistem disco. Útil para dados sensíveis ou efêmeros. |
| Union Filesystem (UnionFS) | Sistema de arquivos que sobrepõe várias camadas em uma única visão unificada, base do armazenamento em camadas de imagens. |
| USER | Instrução do Dockerfile que define o usuário (e grupo) que executa os comandos seguintes e o processo do contêiner. Usar o usuário não-root é uma boa prática. |
| Volume | Armazenamento persistente gerenciado pelo Docker, independente do ciclo de vida do contêiner. É a forma recomendada de guardar dados. |
| Bind Mount | Montagem de um diretório ou arquivo do host dentro do contêiner, com acesso direto ao sistema de arquivos do host. |
| WORKDIR | Instrução do Dockerfile que define o diretório de trabalho para as instruções seguintes e parao contêiner em execução. | 

 
  </div>
  </details>        

  <details>
  <summary> 3.1.2. Boas Práticas </summary>
  <div align="Center">

<br>  

| Objetivo | Diretriz | Explicação |
|----------|----------|------------|
| Armazenamento | Evitar gravar dados na camada gravável do contêiner | Os dados se perdem quando o contêiner é removido e a escrita nessa camada é mais lenta. Usar volumes para dados persistentes. |
| Armazenamento | Fazer Backup dos Volumes | Volumes têm ciclo de vida independente, mas não são protegidos automaticamente. Fazer backups periódicos com ferramentas externas ou contêineres auxiliares. |
| Armazenamento | Preferir "Volumes" a "Bind Mounts", em produção | Volumes são gerenciados pelo Docker, mais portáteis e independente da estrutura de diretórios do host. Bind Mounts ficam melhores no desenvolvimento. |
| Armazenamento | Usar tmpfs para dados efêmeros ou sensíveis | Os dados ficam apenas na memória e não persistem em disco, o que reduz o risco de vazamento. | 
| Build e Cache | Construir imagens multiplataforma com buildx | Permite gerar imagens para amd64 e arm64 com uma única tag, atendendo a diferentes arquiteturas. |
| Build e Cache | Habilitar o BuildKit | Oferece builds paralelos, cache mais eficiente e suporte a secrets e cache mounts. É o padrão nas versões recentes. | 
| Build e Cache | Ordernar instruções das menos para as mais mutáveis | Copiar primeiro os arquivos de dependências e instalar os pacotes, deixando o código-fonte por último, para reaproveitar o cache. |
| Build e Cache | Usar .dockerignore | Exclui .git, node_modules, logs e arquivos locais do Build Context, reduzindo o tempo do build e o risco de vazar dados. |
| Build e Cache | Usar cache mounts (--mount=type=cache) | Mantém o cache de gerenciadores de pacotes (pip, npm, apt) entre builds, sem gravá-lo na imagem. |
| Build e Cache | Usar Multi-Stage Builds | Separar a compilação da execução, mantendo a imagem final só com o necessário - menor de espaço e mais segura. |
| CI / CD | Assinar e Verificar Imagens | Usar ferramentas como Cosign ou Docker Content Trust para garantir a origem e a integridade das imagens. |
| CI / CD | Escanear imagens no Pipeline | Ferramentas como Docker Scout, Trivy ou Grype detectam vulnerabilidades (CVEs) antes do deploy. |
| CI / CD | Reconstruir Imagens Regularmente | Atualiza a imagem base e as dependências com correções de segurança, mesmo sem mudanças no código. |
| CI / CD | Usar cache de Build no CI | Opções como --cache-from e --cache-to aceleram os builds em ambientes que não preservam o cache local. |
| CI / CD | Validar o Dockerfile com um linter | Ferramentas como o Hadolint apontam más práticas e erros comuns antes do build. |
| Compose | Definir healthchecks nos serviços | Permite saber se cada serviço está realmente pronto, e não apenas em execução. | 
| Compose | Não versionar arquivos .env com segredos | Usar .env.example como modelo e injetar os valores reais pelo ambiente ou por um gerenciador de segredos. |
| Compose | Separar configurações por ambiente | Usar múltiplos arquivos (Compose.override.yaml) ou profiles em vez de duplicar o arquivo principal. |
| Compose | Usar depends_on com condition: service_healthy | Garante que um serviço só inicie depois de suas dependências estare, saudáveis, evitando falhas de inicialização. | 
| Contêineres | Configurar variáveis por ambiente | Mantém a mesma imagem para todos os ambientes alterando apenas a configuração (princípio 12-Factor). |
| Contêineres | Manter os contêineres stateless | Contêineres devem ser descartáveis e substituíveis. O estado deve ficar em volumes ou serviços externos. |
| Contêineres | Não instalar SSH no Contêiner | Usar "docker exec" para acesso pontual. SSH aumenta a superfície de ataque e vai contra o modelo de contêineres. |
| Contêineres | Rodar um processo por contêiner | Facilita o escalonamento, os logs, as atualizações e o isolamento de falhas. |
| Contêineres | Usar --rm em tarefas temporárias | Remove o contêiner ao terminar, evitando acúmulo de contêineres parados. |
| Dockerfile | Combinar comandos RUN relacionados | Reduz o número de camadas. Limpe o cache de pacotes (ex.: rm -rf /var/lib/apt/lists/*) na mesma instrução para não ocupar espaço. |
| Dockerfile | Definir WORKDIR explicitamente | Evita cd espalhados e deixa o diretório de trabalho previsível. | 
| Dockerfile | Fixar versões de pacotes e dependências | Garante builds reprodutíveis e evita mudanças inesperadas causadas por novas versões. |
| Dockerfile | Preferir COPY a ADD | COPY é mais previsível. O ADD extrai arquivos e aceita URLs, o que pode causar efeitos inesperados. |
| Dockerfile | Usar a forma exec em CMD e ENTRYPOINT | A forma ("executavel, "arg") faz o processo receber sinais como SIGTERM diretamente, permitindo encerramento limpo. |
| Imagens | Escolher imagens base oficiais e mínimas | Opções como alpine, slim, ou distroless reduzem o tamanho e a superfície de ataque. |
| Imagens | Manter as imagens pequenas | Imagens menores são baixadas mais rápido, ocupam menos espaço e têm menos vulnerabilidades. |
| Imagens | Não incluir ferramentas de build e depuração na imagem final | Compiladores, curl, git e shells ampliam a superfície de ataque sem utilidade em produção. |
| Imagens | Remover arquivos desnecessários | Elimine caches, documentação e arquivos temporários para reduzir o tamanho da imagem. |
| Logs | Configurar rotação de logs | Usar max-size e max-file no driver json-file para evitar que os logs encham o disco. |
| Logs | Escrever logs em stdout e stderr | O docker captura esses fluxos e os integra a log drivers e ferramentas de observabilidade, sem gravar arquivos dentro do contêiner. |
| Logs | Usar o log driver adequado | Para ambientes maiores, envie os logs a um sistema centralizado (Fluentd, Loki, Elastic, Splunk). |
| Recursos | Definir limites de CPU e memória | Opções como --memory - --cpus impedem que um contêiner consuma todos os recursos do host. |
| Recursos | Limitar o número de processos | A opção --pids-limit protege contra fork bombs e vazamentos de processos. |
| Recursos | Monitorar o consumo | Use docker stats, cADvisor ou Prometheus para ajustar os limites com base no uso real. |
| Rede | Não publicar portas desnecessárias | Cada porta publicada amplia a exposição. Serviços internos devem se comunicar pela rede do Docker. |
| Rede | Restringir o Bind a localhost quando possível | Usar "-p 127.0.0.1:8080:80" para que a porta não fique acessível externamente. |
| Rede | Segmentar redes por função | Separar, por exemplo, "frontend" e "backend", para que um serviço comprometido não alcance todos os outros. |
| Rede | Usar redes definidas pelo usuário | Oferecem resolução de nomes por DNS e melhor isolamento do que a rede bridge padrão. |
| Saúde e Monitoramento | Definir Healthcheck | Permite ao Docker saber se a aplicação está respondendo ao reagir a falhas. |
| Saúde e Monitoramento | Definir política de reinício | Usar restart: unless-stopped ou on-failure para recuperar automaticamente contêineres que falham. |
| Saúde e Monitoramento | Monitorar métricas e logs | Coletar métricas com cAdvisor, Prometheus ou ferramentas de APM, e centralizar os logs. |
| Saúde e Monitoramento | Tratar sinais para encerramento gracioso | A aplicação deve tratar sigterm e finaçzar conexões. Usar --init para lidar com sinais e processos zumbis. |
| Segurança | Atualizar o Docker Engine e as imagens | Correções de segurança do Daemon e da imagem base reduzem o risco de exploração de falhas conhecidas. |
| Segurança | Escanear vulnerabilidades | Analisar as imagens regularmente e corrija as CVEs críticas. |
| Segurança | Montar o sistema de arquivos como somente leitura | A opção --read-only impede alterações no contêiner. Usar tmpfs ou volumes apenas onde houver escrita. |
| Segurança | Não colocar segredos em ENV nem na imagem | Valores em ENV ou em camadas ficam visíveis no histórico da imagem. Usar secrets do Docker ou um cofre de segredos. |
| Segurança | Não executar como root | Usar a instrução USER com um usuário sem privilégios, para limitar o impacto de uma invasão. |
| Segurança | Não montar o docker.sock em contêineres | Acesso ao socket equivale a acesso root no host. Evite, ou limite com um proxy restritivo. |
| Segurança | Não usar --privileged | Concede quase todas as permissões do host ao contêiner. Prefira adicionar apenas as capabilities necessárias. |
| Segurança | Remover capabilities desnecessárias | Use --cap-drop ALL e adicione somente o que for preciso com --cap-add. |
| Segurança | Usar modo rootless | O daemon e os contêineres rodam sem root no host, reduzindo o impacto de uma possível fuga do contêiner. |
| Segurança | Usar no-new-privileges | A opção --security-opt no-new-privileges impede que processos ganhem privilégios adicionais. |
| Tags e Versionamento | Aplicar labels no padrão OCI | Labels como org.opencontainers.image.source e version documentam origem, versão e responsável pela imagem. |
| Tags e Versionamento | Evitar a tag latest | Ela é mutável e imprevisível. Usar versões explícitas para builds e deploys reprodutíveis. |
| Tags e Versionamento | Fixar imagens por versão ou digest | O digest é imutável e garante que a mesma imagem seja usada sempre. |
| Tags e Versionamento | Usar versionamento semântico | Tags como 1.4.2, 1.4 e 1 facilitam o controle de atualizações e rollbacks. |
 
  </div>
  </details>          

  <details>
  <summary> 3.1.3. Casos de Uso </summary>
  <div align="Center">

<br>  

| Cenário | Caso | Motivo |
|---------|------|--------|
| Natural | Ambiente de Desenvolvimento Padronizado | Todos da equipe rodam as mesmas versões de runtime, banco e dependências. |
| Natural | Empacotamento de aplicações para deploy | A imagem contém a aplicação e suas dependências, rodando igual em Dev., Hml e Prd. |
| Natural | Pipelines de CI/CD | Builds e testes rodam em ambientes limpos, descartáveis e reproduzíveis. |
| Natural | Microsserviços | Cada serviço tem seu próprio ambiente, versão de linguagem e ciclo de deploy, de forma isolada. |
| Natural | Stacks Locais com Vários Serviços | O Docker Compose sobe aplicação, banco, cache e fila com um único comando. |
| Natural | Testes de Integração | Bancos e dependências efêmeras são criados e destruídos a cada execução. |
| Natural | Experimentação Rápida | Testar uma ferramenta nova sem instalar nada no host. |
| Natural | Implantações Pequenas e Médias | Um servidor único ou poucos hosts com Compose atendem muitos projetos sem a complexidade de um orquestrador. |
| Natural | Migração Gradual de Aplicações Legadas | Colocar uma aplicação antiga em um contêiner é um primeiro passo para modernização, com menos esforço para reescrita. |
| Outra Tecnologia | Segurança mais Rígida, sem daemon com privilégios (Podman) | Funciona sem daemon e por padrão sem root, com CLI compatível com a do Docker. Comum em ambientes Red Hat. |
| Outra Tecnologia | Licenciamento do Docker Desktop em Empresas Grandes (Podman, Rancher, Colima, OrbStack) | Docker Desktop exige assinatura paga em empresas acima de certo porte. |
| Outra Tecnologia | Orquestração em largsa escala, alta disponibilidade e autoescalonamento (Kubernetes) | Oferece escalonamento, self-healing, rolling updates e um grande ecossistema. Docker Swarm tem menos adoção e evolução. | 
| Outra Tecnologia | Isolamento forte entre cargas não confiáveis (gVisor, Kata Containers, Firecracker) | Contêineres compartilham o kernel do host, o que é um risco em cenários multi-tenant ou com código de terceiros. |
| Outra Tecnologia | Isolamento Total, outro Kernel ou S.O (VMs, KVM, VMware, Hyper-V, VirtualBox) | Contêineres compartilham o kernel do host, e uma VM roda um S.O próprio. |
| Outra Tecnologia | Ambientes que se comportam como Mini Servidores persistentes (LXC / LXD, Incus) | Contêineres de sistema, com init, múltiplos processos e ciclo de vida longo, parecidos com uma VM leve. |
| Outra Tecnologia | Funções curtas e orientadas a eventos, sem gerenciar infraestrutura (AWS Lambda, Azure Functions) | Escalam a zero, cobram por execução e dispensam gerenciar hosts. |
| Outra Tecnologia | Rodar contêineres sem gerenciar servidores ou cluster (AWS Fargate, Azure Container Apps) | Você fornece a imagem, e a plataforma cuida da infraestrutura e do escalonamento. | 
| Outra Tecnologia | Deploy simples de aplicações sem lidar com contêineres (PaaS - Heroku, Rendes, Fly.io, Railway) | Menos controle, porém com muito menos trabalho operacional. |
| Outra Tecnologia | Builds sem acesso a um daemon (Buildah, Kaniko, BuildKit isolado) | Constroem imagens sem exigir um daemon com privilégios elevados. |
| Outra Tecnologia | Imagens sem Dockerfile, para uma linguagem específica (Jib, ko, Cloud Native Buildpacks) | Geram imagens otimizadas e seguras diretamente do código, sem escrever Dockerfile. |
| Outra Tecnologia | Builds reprodutíveis e gerenciamento declarativo de dependências (Nix) | Garante ambientes determinísticos, sem depender de camadas de imagem. |
| Outra Tecnologia | Máxima performance, acesso direto ao hardwaare (Bare Metal) | Cargas como banco de dados de alto desempenho, HPC e GPU intensiva podem sofrer com a camada de abstração. |
| Outra Tecnologia | Aplicações Desktop Gráficas (Flatpak, Snap, AppImage) | Foram feitos para distribuir aplicativos com interface gráfica. |
| Outra Tecnologia | Gerenciar configurações de servidores existentes (Ansible, Puppet, Chef, Terraform) | Atendem a infraestrutura mutável ou provisionamento de recursos, não o empacotamento de aplicações. |
| Outra Tecnologia | Aplicações WebAssembly e Execução muito leve (WasmEdge, Wasmtime, Spin) | Inicializam em milissegundos, com isolamento por sandbox e menor consumo. |
| Outra Tecnologia | Aplicação que é um único binário (Systemd + Binário Estático) | Para um serviço simples e auto-contido, um contêiner pode ter complexidade desnecessária. | 

  </div>
  </details> 

</div>
</details>
  
  
<details>
  <summary><b> 3.2. Kubernetes - Referência: <a href="https://kubernetes.io/docs/home/"> Documentação Técnica</a></b></summary>
  <div align="left">

<br>
    
  <details>
  <summary> 3.2.1. Glossário </summary>
  <div align="Center">

<br>  

| Nome  | Descrição |
|-------|-----------|
| Admission Controller | Plugin do API Server que intercepta requisições depois da autenticação e autorização, para validá-las ou modificá-las, antes de gravá-las no etcd. |
| Affinity / Anti-Affinity | Regras que influenciam onde o scheduler aloca Pods. Node Affinity os atrai a nós com certos labels, e Pod (Anti) Affinity os aproxima ou afasta de outros pods. |
| Annotation | Metadado chave-valor não identificador, usado por ferramentas e controllers para guardar informações extras (Ao contrário das labels, não serve para seleção). |
| API Server (kube-apiserver) | Componente do Control Plane que expõe a API REST do Kubernetes. É o ponto de entrada de todas as operações e o único que se comunica diretamente com o etcd. |
| Cloud Controller Manager | Componente que integra o cluster à API do provedor de nuvem, gerenciando nós, rotas e load balancers. |
| Cluster | Conjunto de máquinas (nós) que executa aplicações em contêineres, composto por um control plane e worker nodes. |
| Cluster Autoscaler | Componente que adiciona ou remove nós automaticamente, conforme haja Pods Pendentes por falta de recursos ou nós subutilizados. |
| ClusterIP | Tipo padrão de service, que expõe o serviço em um IP virtual acessível apenas dentro do cluster. |
| CNI (Container Network Interface) | Especificação e conjunto de plugins que configuram a rede dos Pods. Exemplo: Calico, Cilium, Flannel e Weave. |
| ConfigMap | Objeto que armazena configuração não sensível (pares chave-valor ou arquivos), separando-a da imagem do contêiner. | 
| Container Runtime | Software que executa os contêineres em cada nó (Ex.: Containerd, CRI-O). |
| Context | Combinação de cluster, usuário e namespace de Kubeconfig, que define para onde o kubectl envia os comandos. |
| Control Loop | Ciclo contínuo de um controller: Observa o estado atual, compara com o estado desejado e age para reduzir a diferença (Reconciliação). |
| Control Plane | Conjunto de Componentes que gerencia o Cluster: API Server, etcd, scheduler e Controller Manager. |
| Controller | Processo que executa um control loop para um tipo de recurso (Ex.: Deployment, ReplicaSet, Node). |
| Cordon / Drain | Cordon marca um nó como não agendável. Drain o esvazia, removendo os Pods de forma controlada, para manutenção. |
| CoreDNS | Servidor DNS do Cluster, responsável pela resolução de nomes de Services e Pods (Ex.: servico.namespace.svc.cluster.local). |
| CRD (Custom Resource Definition) | Recurso que estende a API do Kubernetes com novos tipos de objeto, criados e gerenciados como os nativos. |
| CRI (Container Runtime Interface) | Interface que permite ao kubelet se comunicar com diferentes container runtimes. |
| CronJob | Recurso que cria Jobs de forma agendada, usando a sintaxe do Cron. |
| CSI (Container Storage Interface) | Padrão que permite sistemas de armazenamento de terceiros se integrarem ao Kubernetes por meio de Drivers. | 
| DaemonSet | Garante que uma cópia de um Pod rode em todos os nós (ou em um subconjunto). Útil para agentes de logs, monitoramento e rede. | 
| Deployment | Recurso que gerencia Pods stateless por meio de ReplicaSets, com atualização gradual, rollback e escalonamento. |
| Desired State | Estado desejado dos recursos, declarado em manifestos. O Kubernetes trabalha continuamente para fazer o estado real corresponder a ele. |
| Endpoints / EndpointSlice | Objetos que listam os endereços IP e Portas dos Pods por trás de um service. O endpointslice é a versão mais escalável. |
| Ephemeral Container | Contêiner temporário adicionado a um Pod em execução, usado para depuração. |
| etcd | Banco de dados chave-valor distribuído e consistente, que armazena todo o estado do cluster. | 
| Eviction | Remoção de um Pod de um nó, por pressão de recursos, drain ou preempção por prioridade. | 
| Finalizer | Chave em um objeto que impede sua exclusão até que um controller conclua tarefas de limpeza. | 
| Gateway API | SUcessor do Ingress, com API mais espressiva e flexível (Gateway, HTTPRoute) para gerenciar o tráfego de entrada. | 
| Helm | Gerenciador de pacotes do Kubernetes. Um chart agrupa manifestos parametrizáveis, instalados como releases versionadas. | 
| HPA (Horizontal Pod Autoscaler) | Ajusta automaticamente o número de réplicas de um Deployment (ou similar), com base em CPU, memória ou métricas customizadas. |
| Ingress | Objeto que define regras de roteamento HTTP/HTTPS externo para Services (Host, Caminho, TLS). Exige um Ingress Controller. |
| Ingress Controller | Componente que Implementa as regras do Ingress (NGINX Ingress, Traefik, HAProxy). |
| Init Container | Contêiner que roda e termina antes dos contêineres principais do Pod, usado para preparar o ambiente (Migrações, espera por dependências). |
| Job | Recurso que executa um ou mais Pods até a conclusão bem-sucedida de uma tarefa finita. |
| Kind / Minikube | Ferramentas para criar clusters Kubernetes locais em desenvolvimento e testes. O kind usa contêineres Docker como nós. |
| kube-controller-manager | Component do control plane que executa os principais controllers (Node, Deployment, ReplicaSet, Job etc.). |
| kube-proxy | Agente em cada nó que implementa as regras de rede dos Services, encaminhando o tráfego aos Pods (via iptables ou IPVS). |
| kube-scheduler | Component que decide em qual nó cada novo Pod será executado, com base em recursos, restrições e afinidades. |
| kubeconfig | Arquivo com clusters, usuários e contexts usados pelo kubectl para acessar os clusters. |
| kubectl | Ferramenta de linha de comando para interagir com a API do Kubernetes. |
| kubelet | Agente que roda em cada nó, garantindo que os contêineres descritos nos Pods estejam em execução e saudáveis. |
| Kubernetes (K8s) | Plataforma de código aberto para orquestração de contêineres. O "8" em "K8s" representa as oitro letras entre "K" e o "s". |
| Kustomize | Ferramenta nativa (integrada ao kubectl) que personaliza manifestos por bases e overlays, sem templates. | 
| Label | Par chave-valor associado a objetos, usado para identificar, agrupar e selecionar recursos. |
| LimitRange | Política que define valores mínimos, máximos e padrão de recursos para contêineres ou Pods em um namespace. | 
| Liveness Probe | Verificação que detecta se um contêiner travou. Se falhar, o kubelet o reinicia. |
| LoadBalancer | Tipo de Service que provisiona um balanceador de carga externo no provedor da Nuvem. |
| Managed Kubernetes | Serviço em que o provedor gerencia o control plane (EKS, GKE, AKS). |
| Manifest | Arquivo YAML ou JSON que descreve declarativamente um objeto do Kubernetes. |
| Metrics Server | Componente que coleta métricas de uso de CPU e memória de nós e Pods, usadas por kubectl top e pelo HPA. | 
| Namespace | Divisão lógica do cluster que isola recursos, nomes, quotas e políticas de acesso entre equipes ou ambientes. |
| NetworkPolicy | Regra que controla o tráfego de rede permitido entre Pods e destinos externos. Exige um plugin CNI compatível. |
| Node | Máquina (Física ou Virtual) do cluster onde os Pods são executados. |
| NodePort | Tipo de Service que expõe o serviço em uma porta Fixa, em todos os Nós. | 

 
  </div>
  </details>      

</div>
</details>

</div>
</details>

----

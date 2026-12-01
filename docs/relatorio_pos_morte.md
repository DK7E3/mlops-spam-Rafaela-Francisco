# Relatório Técnico de Pós-Morte: Falha HTTP 500 e Degradação de Latência em `/predict` após Deploy da `v2`

> **Data:** 30/11/2026  
> **Severidade:** `SEV2` (Alto — função principal `/predict` indisponível com erro 500, com sondas `/health` e `/ready` ativas)  
> **Serviço / Versão afetada:** `spam-api` (`v2` — branch `simulado/incidente-v2`, commit `dcfd47c`)  
> **Versão de recuperação:** `v1` (`REVISION 1` → restaurada como `REVISION 3`)  
> **Dupla (Papéis):** Rafaela & Francisco (alternância entre Comandante do Incidente, Responsável Técnico e Relator)

---

## 1. Resumo (3 a 5 linhas)

Em 30/11/2026, às `21:16:43`, a implantação da imagem `spam-api:v2` no cluster Kubernetes local introduziu uma regressão na etapa de pós-processamento da rota `POST /predict`, provocando lentidão acima de `850 ms` por chamada e retorno de erro HTTP `500` em 100% das inferências autenticadas. As sondas `GET /health` e `GET /ready` permaneceram em `200 OK`, mantendo os pods da `v2` ativos no `Service`. O incidente foi detectado pelas métricas operacionais (`erros_5xx: 70`, `latencia_media_ms: 503.4`), pelos logs estruturados `ERROR` e pelo alerta automático do script `scripts/verificar_saude.py`. A contenção foi realizada às `21:23:01` via rollback para a `v1` (`kubectl rollout undo deployment/spam-api`), restabelecendo integralmente o serviço às `21:23:26` e validando 50 novas predições sem erros às `21:25:06`.

---

## 2. Impacto

* **Janela do incidente:** `21:17:27` (conclusão do rollout da `v2`) até `21:23:26` (conclusão do rollback para `v1`) — duração total de **5 min 59 s**.
* **Tempo até detectar (TTD):** **3 min 06 s** entre a entrada em operação da `v2` (`21:17:27`) e a confirmação dos erros `500` nos sinais da carga inicial (`21:20:33`).
* **Tempo até recuperar (TTR):** **5 min 59 s** desde o rollout da `v2` (`21:17:27`) até o término do rollback para a `v1` (`21:23:26`), sendo apenas **25 segundos** de execução efetiva do `rollout undo`.
* **Rotas e funcionalidades afetadas:**
  * `POST /predict`: 70 requisições autenticadas falharam com HTTP `500 Internal Server Error` e tempo de resposta entre `853 ms` e `912 ms`.
  * `GET /health`, `GET /ready` e `GET /metrics`: permaneceram respondendo `200 OK`.
* **Efeito percebido pelo usuário:** impossibilidade de classificar mensagens na interface web (`"Erro ao processar a solicitação."`) acompanhada de alta latência por tentativa, apesar de o indicador de saúde exibir `"Serviço saudável"` na `versão v2`.

---

## 3. Linha do Tempo

*(Todos os horários abaixo estão padronizados no fuso local `UTC-04:00`; nos logs brutos dos containers, o relógio interno registra o equivalente em `UTC`, `+4h`.)*

| Hora | Evento | Fonte |
|---|---|---|
| `21:16:28` | Baseline da `v1` (`REVISION 1`) validada saudável (`requisicoes: 153`, `erros_5xx: 0`, `latencia_media_ms: 2.8`) | `scripts/verificar_saude.py` |
| `21:16:43` | Aplicação do manifesto da `spam-api:v2` no cluster Kubernetes (`REVISION 2`) | Terminal / `kubectl apply` |
| `21:17:27` | Rollout da `v2` concluído com 2 réplicas `1/1 Running` (`678db6d58f-58dx7` e `678db6d58f-pzp72`) | `kubectl rollout status` / `kubectl get pods` |
| `21:20:26` | Sondagem confirma `/health` (`200`) e `/ready` (`200`) respondendo `"versao": "v2"` | Teste de carga / API HTTP |
| `21:20:33` | Lote de 50 requisições em `/predict` resulta em 50 erros HTTP `500` (`erros_5xx: 50`, `latencia_media_ms: 480.5`) | `GET /metrics` |
| `21:21:17` | Novo lote de 20 requisições confirma falha contínua; métricas atingem `erros_5xx: 70` e `latencia_media_ms: 503.4` e logs registram `"nivel": "ERROR"` (ex.: `id: "541eed03"`, `ms: 853.94`) | `GET /metrics` e `kubectl logs` (`01:21:17 UTC`) |
| `21:22:00` | Monitor operacional dispara alerta JSON `"muitos erros 5xx detectados"` (`erros_5xx: 70`, `limite: 5`) | `scripts/verificar_saude.py` |
| `21:23:01` | Comandante aciona contenção imediata com `kubectl rollout undo deployment/spam-api` | `kubectl rollout history` |
| `21:23:26` | Rollback concluído (`REVISION 3`), restaurando o ReplicaSet da `v1` (`6b74c9c9f-jsbpx` e `6b74c9c9f-mswgw`) | `kubectl rollout status` / `kubectl get pods` |
| `21:25:06` | Validação pós-rollback com 50 requisições retorna `50/50` HTTP `200 OK` na `versao: "v1"` (`erros_5xx: 0`, `latencia_media_ms: 47.2`) | Teste de validação + `kubectl logs` (`01:25:06 UTC`) |
| `21:25:20` | Monitor confirma `"OK: serviço saudável"` (`erros_5xx: 0`, `latencia_media_ms: 45.4`), encerrando o incidente | `scripts/verificar_saude.py` |

---

## 4. Evidências e Caderno de Investigação

### 4.1 Caderno de Investigação (Do Sintoma à Causa)

| Hora | Observação (Sintoma) | Hipótese | Teste Realizado | Resultado |
|---|---|---|---|---|
| `21:20:33` | 50 erros `500` ao enviar lote de classificação após deploy da `v2` | Regressão introduzida na imagem `spam-api:v2` | Consultar `/metrics` e inspecionar `kubectl logs -l app=spam-api` | **Confirmado:** logs JSON mostram `"status": 500`, `"rota": "/predict"`, `"versao": "v2"` e `"ms": ~854` |
| `21:21:14` | Pods seguem `1/1 Running` com `0` reinícios e `/health` + `/ready` em `200` | Falha de infraestrutura, `OOMKilled` ou modelo não carregado | Consultar `GET /ready`, `kubectl get pods` e `kubectl get endpoints spam-api` | **Descartado:** endpoints ativos (`10.1.0.20:8000,10.1.0.21:8000`), sem reinícios e `status: "pronto"` |
| `21:22:00` | `latencia_media_ms` caiu de `503.4` para `472.1` após cessar a carga em `/predict` | Diluição da métrica pelas sondas periódicas do Kubernetes | Verificar nos logs as chamadas de `10.1.0.1` a `/health` e `/ready` | **Confirmado:** probes de ~1 ms entram na mesma lista `latencies_ms` de `/predict` |

### 4.2 Registros Reais Coletados

* **Métricas (`GET /metrics`) no pico do incidente (`21:21:17`):**
  ```json
  {"requisicoes": 120, "erros_5xx": 70, "latencia_media_ms": 503.4}
  ```

* **Amostra de respostas HTTP `500` em `POST /predict` (`v2`):**
  ```json
  [
    {"status": 500, "ms": 881.9, "X-Request-ID": "1d7e7af4", "body": "{\"detail\":\"Erro interno ao processar a classificação na v2.\"}"},
    {"status": 500, "ms": 888.9, "X-Request-ID": "d836c3a0", "body": "{\"detail\":\"Erro interno ao processar a classificação na v2.\"}"}
  ]
  ```

* **Logs estruturados da API durante o incidente (`kubectl logs -l app=spam-api`):**
  ```json
  {"hora": "01:21:17", "nivel": "ERROR", "mensagem": "falha interna na requisição", "versao": "v2", "id": "541eed03", "rota": "/predict", "status": 500, "ms": 853.94}
  {"hora": "01:21:17", "nivel": "ERROR", "mensagem": "falha interna na requisição", "versao": "v2", "id": "8caac341", "rota": "/predict", "status": 500, "ms": 858.75}
  ```

* **Saída do monitor de alertas (`scripts/verificar_saude.py` às `21:22:00`):**
  ```json
  {"hora": "21:22:00", "nivel": "INFO", "origem": "automacao-saude", "mensagem": "OK: serviço saudável", "url": "http://localhost:8080", "requisicoes": 128, "erros_5xx": 70, "latencia_media_ms": 472.1}
  {"hora": "21:22:00", "nivel": "ALERTA", "origem": "automacao-saude", "mensagem": "muitos erros 5xx detectados", "erros_5xx": 70, "limite": 5}
  ```

* **Estado dos pods, CronJob e revisões no Kubernetes (`kubectl`):**
  ```text
  # Durante o incidente (REVISION 2 - v2):
  NAME                             READY   STATUS      RESTARTS   AGE     IP
  spam-api-678db6d58f-58dx7        1/1     Running     0          95s     10.1.0.20
  spam-api-678db6d58f-pzp72        1/1     Running     0          83s     10.1.0.21
  verificar-saude-29934795-2zdkp   0/1     Completed   0          3m18s   10.1.0.19

  # Após kubectl rollout undo deployment/spam-api (REVISION 3 - retorno à v1):
  NAME                             READY   STATUS      RESTARTS   AGE     IP
  spam-api-6b74c9c9f-jsbpx         1/1     Running     0          54s     10.1.0.24
  spam-api-6b74c9c9f-mswgw         1/1     Running     0          66s     10.1.0.23
  verificar-saude-29934800-mt7mr   0/1     Completed   0          4m7s    10.1.0.22
  ```

* **Logs e monitor após o rollback para `v1` (`21:25:06` – `21:25:20`):**
  ```json
  {"hora": "01:25:06", "nivel": "INFO", "mensagem": "requisição atendida", "versao": "v1", "id": "ae829baf", "rota": "/predict", "status": 200, "ms": 2.46, "rotulo": "nao_spam", "probabilidade": 0.59}
  {"hora": "21:25:20", "nivel": "INFO", "origem": "automacao-saude", "mensagem": "OK: serviço saudável", "url": "http://localhost:8080", "requisicoes": 76, "erros_5xx": 0, "latencia_media_ms": 45.4}
  ```

---

## 5. Causa Provável e Cinco Porquês

**Causa técnica confirmada:** A versão `v2` (commit `dcfd47c` na branch `simulado/incidente-v2`) introduziu uma rotina experimental de pós-processamento antes da inferência em `POST /predict` com bloqueio síncrono (`time.sleep(0.85)`) seguido de exceção HTTP `500`, interrompendo todas as classificações autenticadas sem afetar o carregamento inicial do modelo.

| Pergunta | Resposta |
|---|---|
| **1. Por que as classificações falharam para quem usava o serviço?** | Porque `POST /predict` passou a demorar ~855 ms e responder HTTP `500` em todas as chamadas autenticadas. |
| **2. Por que `POST /predict` devolveu HTTP `500` com alta latência?** | Porque a imagem `spam-api:v2` continha uma etapa experimental defeituosa no fluxo de inferência antes do `modelo.predict_proba`. |
| **3. Por que essa imagem defeituosa entrou em execução no cluster?** | Porque a imagem `spam-api:v2` foi construída a partir de uma branch experimental sem passar pelos portões obrigatórios do pipeline (`pytest` teria bloqueado a falha em `test_predict_sucesso`). |
| **4. Por que o Kubernetes considerou os pods da `v2` prontos e saudáveis?** | Porque `livenessProbe` (`/health`) e `readinessProbe` (`/ready`) validam apenas o processo HTTP e o objeto `modelo` em memória, sem executar uma predição de teste. |
| **5. Por que a contenção exigiu comando manual de `rollout undo`?** | Porque o script `verificar_saude.py` só aciona recuperação automática quando `/health` falha 3 vezes seguidas, limitando-se a emitir alerta quando `/health` permanece `200` durante pico de erros `5xx`. |

---

## 6. Mitigação, Recuperação e Avaliação da Resposta

* **Ação de contenção aplicada:** Rollback imediato do `Deployment` para a revisão anterior (`v1`) com `kubectl rollout undo deployment/spam-api`, concluído sem indisponibilidade adicional graças à estratégia `RollingUpdate` (`maxUnavailable: 0, maxSurge: 1`).
* **Checklist de validação pós-rollback:** todos os 6 critérios aprovados (`/health` `200`, `/ready` `200`, `50/50` respostas `200` em `/predict` com `versao: "v1"`, `erros_5xx: 0`, latência média normalizada em `45.4 ms` e ausência de novos logs `ERROR`).
* **O que funcionou bem:**
  * Rastreabilidade imediata via `X-Request-ID` e campo `"versao": "v2"` nos logs JSON;
  * Detecção clara do salto de `erros_5xx` em `/metrics` e alerta automático emitido por `scripts/verificar_saude.py`;
  * Versionamento explícito de imagens (`spam-api:v1` vs `spam-api:v2`), permitindo `rollout undo` limpo em 25 segundos.
* **O que não funcionou / limitações observadas:**
  * Sondas `/health` e `/ready` verdes mascararam a falha funcional do endpoint `/predict` no painel de status;
  * As chamadas frequentes das probes (~1 ms) diluíram `latencia_media_ms` de `503.4 ms` para `472.1 ms` poucos segundos após o fim da carga;
  * Divergência de fuso horário entre logs do container (`UTC`) e logs do script de monitoramento no host (`UTC-04:00`).

---

## 7. Ações Corretivas e Preventivas (Plano de Ação)

| Ação | Tipo | Responsável | Prazo | Como verificar |
|---|---|---|---|---|
| Manter a branch `main` livre da regressão da `v2` e exigir PR protegido pelos 4 jobs do CI antes de qualquer build de release | Corretiva | Francisco | Imediato | `pytest -v` aprova os 10 testes na `main` e bloqueia a branch `simulado/incidente-v2` |
| Adicionar teste de fumaça (*smoke test*) no container recém-construído no job `docker` do GitHub Actions | Preventiva | Rafaela | 2 dias | Pipeline executa `POST /predict` contra o container antes do `docker push` |
| Separar a medição de latência de `/predict` das rotas de sonda (`/health` e `/ready`) em `/metrics` | Preventiva | Francisco | 2 dias | `latencia_media_ms` permanece estável mesmo após dezenas de chamadas de `livenessProbe`/`readinessProbe` |
| Padronizar timestamps em formato ISO-8601 UTC nos logs da API e do `verificar_saude.py` | Preventiva | Rafaela | 3 dias | Logs do container e do monitor exibem o mesmo fuso (`Z` / UTC) em teste local |

---

## 8. Melhorias de Observabilidade

* **Logs:** Padronizar o campo `hora` em ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`) tanto em `app/main.py` quanto em `scripts/verificar_saude.py` para eliminar diferença de fuso na correlação da linha do tempo, além de incluir o detalhe/classe do erro interno nos logs `ERROR`.
* **Métricas:** Contabilizar `latencies_ms` exclusivamente para requisições de negócio (`POST /predict`) — ou expor latência separada por rota — evitando que probes de `1 ms` em `/health` e `/ready` escondam degradações de performance.
* **Alertas:** Incluir validação de `GET /ready` em `scripts/verificar_saude.py` e no `CronJob`, além de adicionar alerta baseado em taxa de erro por janela de tempo (em vez de apenas contador acumulado) para disparar contenção mais rápida após novos deploys.

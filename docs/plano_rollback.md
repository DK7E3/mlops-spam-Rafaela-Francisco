# Plano de Rollback e Resposta a Incidentes

> **Serviço:** Classificador de Spam (`spam-api`)  
> **Dupla:** Rafaela & Francisco  
> **Versão estável de referência:** `v1`

---

## 1. Plano de Rollback

| Item | Definição Operacional |
|---|---|
| **Gatilho** | Reverter imediatamente após uma mudança recente caso ocorra qualquer um dos sinais:<br>• `erros_5xx > 5` em `/metrics` ou alerta `muitos erros 5xx detectados`;<br>• `latencia_media_ms > 500` ms sustentada em `/metrics`;<br>• `GET /ready` retornando `503` ou novos pods em `CrashLoopBackOff` / `OOMKilled`;<br>• Queda total de disponibilidade (`GET /health` falhando por 3 checagens seguidas). |
| **Quem decide** | Qualquer integrante da dupla atuando como **Comandante do Incidente** (Rafaela ou Francisco) tem autonomia para acionar o rollback sem aguardar diagnóstico completo da causa raiz (*conter antes de corrigir*). |
| **Comando (Kubernetes)** | **1. Verificar revisões:**<br>`kubectl rollout history deployment/spam-api`<br>**2. Reverter para a revisão anterior (ou revisão específica):**<br>`kubectl rollout undo deployment/spam-api`<br>*(ou `kubectl rollout undo deployment/spam-api --to-revision=1` / `kubectl set image deployment/spam-api spam-api=spam-api:v1`)*<br>**3. Confirmar conclusão do rollout:**<br>`kubectl rollout status deployment/spam-api` |
| **Comando (Git / Render CD)** | Caso a mudança defeituosa tenha ido à branch `main`:<br>`git revert <hash-do-commit> --no-edit && git push origin main`<br>*(dispara o pipeline de 4 etapas e o Deploy Hook no Render com o código anterior).* |
| **Validação** | Executar os 6 critérios da seção 3 abaixo (`/health` `200`, `/ready` `200`, `/predict` `200` com `versao: "v1"`, `erros_5xx` estabilizado, latência normalizada e logs sem novos `ERROR`). |
| **Comunicação** | Publicar mensagem curta de status no início, a cada atualização relevante e no encerramento do incidente (modelo na seção 4), registrando os horários exatos. |

> **Atenção — O que o `rollout undo` NÃO desfaz:**  
> O comando `kubectl rollout undo deployment/spam-api` reverte apenas o template do `Deployment` (imagem, variáveis declaradas diretamente no manifesto e recursos). **Ele não reverte alterações feitas em `Secret` (`spam-api-env`) nem em `ConfigMap`.**  
> Se a causa do incidente for uma configuração externa incorreta ou ausente:
> 1. Recrie/atualize o segredo correto (`kubectl create secret generic spam-api-env --from-env-file=.env --dry-run=client -o yaml | kubectl apply -f -`);
> 2. Reinicie os pods para releitura das variáveis (`kubectl rollout restart deployment/spam-api`).

---

## 2. Checklist de Resposta a Incidentes (Passo a Passo)

1. **Confirmar o impacto e classificar a severidade:**
   * **SEV1 (Crítico):** serviço indisponível para todos (nenhum pod `Ready` / `/health` fora do ar).
   * **SEV2 (Alto):** função principal (`/predict`) falhando com `5xx` total ou parcialmente.
   * **SEV3 (Médio):** serviço degradado, mas respondendo (ex.: latência acima de `500 ms`).
   * **SEV4 (Baixo):** anomalia menor sem impacto perceptível ao usuário (ex.: avisos nos logs).
2. **Definir papéis na dupla e avisar sobre o incidente:**
   * **Comandante / Comunicação + Relator:** coordena decisões, envia mensagens de status e anota horários na linha do tempo.
   * **Responsável Técnico:** coleta evidências nos sinais e executa a contenção.
3. **Decidir: reverter ou corrigir:**
   * Afeta quem usa agora **e** houve deploy/mudança recente? → **Executar rollback imediatamente.**
   * Mudança foi em `Secret`/`ConfigMap`? → **Reaplicar configuração correta + `rollout restart`.**
4. **Executar a mitigação e anotar o horário exato** de início e término.
5. **Validar a recuperação** com o checklist da seção 3.
6. **Consolidar a linha do tempo** com horários em formato único (`HH:MM:SS`) e fonte de cada fato.
7. **Preencher o Relatório Técnico / Pós-morte** em `docs/relatorio_pos_morte.md` (sem apontar culpados, com ações corretivas, preventivas e melhorias de observabilidade).

---

## 3. Checklist de Validação Pós-Recuperação

- [ ] `GET /health` responde `200 OK` com `"versao": "v1"`
- [ ] `GET /ready` responde `200 OK` com `"status": "pronto"`
- [ ] Interface web exibe o selo **`versão v1`** e **`Serviço saudável`**
- [ ] `POST /predict` devolve `200 OK` com `rotulo`, `probabilidade` e `versao: "v1"`
- [ ] Contador `erros_5xx` em `/metrics` parou de subir e a `latencia_media_ms` voltou ao patamar normal (`< 50 ms` localmente)
- [ ] Logs da aplicação (`kubectl logs deployment/spam-api --tail=20`) não apresentam novos registros `"nivel": "ERROR"`
- [ ] Equipe/interessados avisados do encerramento do incidente

---

## 4. Modelo de Mensagem de Status

```text
[HH:MM] SEV2: falhas e lentidão na rota /predict
Impacto: classificações de mensagens retornando erro 500 / alta latência na versão v2.
Ação: coletando evidências e iniciando rollback para a versão v1.
Próxima atualização: HH:MM
```

```text
[HH:MM] RESOLVIDO: serviço spam-api restaurado na versão v1
Impacto encerrado: /health, /ready e /predict operando normalmente sem novos erros 5xx.
Próximo passo: publicação do relatório técnico de pós-morte.
```

---

## 5. Guia Rápido de Comandos de Diagnóstico (`kubectl` e API)

| Sintoma observado | Comandos para investigar sinais e coletar evidências |
|---|---|
| **Visão geral do cluster e endpoints** | `kubectl get pods -o wide`<br>`kubectl get endpoints spam-api`<br>`kubectl rollout status deployment/spam-api`<br>`kubectl rollout history deployment/spam-api` |
| **Erros `5xx` ou falha na inferência** | `curl -i http://localhost:8080/metrics`<br>`curl -i http://localhost:8080/ready`<br>`kubectl logs deployment/spam-api --tail=50`<br>`python scripts/verificar_saude.py --url http://localhost:8080 --once` |
| **Pod não inicia ou `CrashLoopBackOff`** | `kubectl logs --previous <nome-do-pod>`<br>`kubectl describe pod <nome-do-pod>`<br>`kubectl get events --sort-by=.metadata.creationTimestamp` |
| **Reinícios constantes ou lentidão (`OOMKilled`)** | `kubectl describe pod <nome-do-pod>` *(conferir `Last State`, `Reason: OOMKilled`, `Exit Code: 137` e `Limits`)*<br>`kubectl top pods` *(se metrics-server estiver ativo)* |

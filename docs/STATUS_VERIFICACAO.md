# Status de verificação

Última atualização: 26/11/2026 (versão final: tag `v1.1-tcc`; a `v1.0-tcc` é a versão enviada ao professor em 06/11/2026).
Este documento registra, sem otimismo, o que foi executado, o que foi verificado e o que continua sem validação.
Ele **substitui** o registro de 29/09/2026, quando nada havia sido executado (resumo no fim, como histórico).

## 1. Onde o código foi executado

| Ambiente | Configuração | Uso |
|---|---|---|
| GitHub Actions, medições principais (7/10/2026) | Ubuntu 24, 2 vCPU, 7,9 GB, Docker 28.0.4, OpenTofu 1.13.1, Ansible core 2.21.5 | 160 execuções do IaC e 60 do *baseline* imperativo, deriva e segurança |
| GitHub Actions, replicações (23/10 e 6/11/2026) | Ubuntu 26, 4 vCPU, 16 GB, Docker 29.4.2, OpenTofu 1.13.2 | Duas replicações do IaC, uma do *baseline* e validações |
| Máquina local (Windows 11) | Python, sem Docker, Terraform nem Ansible | Geração dos cenários e análise estatística |

As versões das ferramentas de qualidade e o hardware de cada execução estão em `resultados/versoes.txt` e nos arquivos `ambiente_*.txt`.
Nada foi executado com o HashiCorp Terraform: todas as execuções usaram OpenTofu.

## 2. Executado e verificado

| Item | Resultado |
|---|---|
| Verificações estáticas (`validar.yml`: `tofu fmt`, `validate`, TFLint, Trivy config, ansible-lint, yamllint, gitleaks) | Rodam a cada envio; a execução mais recente (23/11/2026) foi aprovada |
| IaC: criação ponta a ponta do ambiente de uma escola, **160 execuções** (16 conjuntos de 10; 2 vCPU) | 0 falhas; idempotência 160 de 160; 16 de 16 conjuntos com um único estado final |
| *Baseline* imperativo, **60 execuções** (3 portes, com e sem cache; 2 vCPU) | Todas concluídas; ao reexecutar o script sobre o ambiente existente, 5 de 7 passos falham |
| Comparação de tempo IaC x *baseline* | Usa só as 60 execuções do IaC no cenário completo com N = 1, contra as 60 do *baseline*; as outras 100 do IaC (N > 1 e perfil leve) não têm *baseline*. O IaC foi de 4,6 a 17,1 s mais lento em 5 das 6 condições; o porte grande sem cache foi 8,5 s mais rápido |
| Escalabilidade (M5) | 12 cenários nas medições principais; `completo_medio_n05` e `completo_grande_n05` só couberam na máquina de 16 GB (replicações) |
| Deriva (M3) | **70 de 100** alterações detectadas. Não detecta alteração interna ao contêiner, estado transitório (pausa) nem vínculo extra de rede; duas remediações (limite de memória do MariaDB e desconexão de rede) não convergem em um único `apply` |
| Segurança (M4) | **1 de 6** deficiências plantadas detectada (senha em texto puro, pelo gitleaks); Trivy e Checkov não têm regras para o provedor Docker |
| Replicação 1 (4 vCPU, Docker 29) | 80 execuções do IaC e 30 do *baseline*, sem falha de execução; **idempotência 0 de 80** (o módulo não declarava o gateway das redes) |
| Correção e Replicação 2 (código corrigido) | 80 de 80 idempotentes, 0 falhas, estado final consistente; validações anteriores (16 execuções) e deriva de novo em 70 de 100 |
| Variabilidade entre máquinas do CI | Medianas do mesmo código variaram de 0,81 a 1,42 vez entre as duas replicações; causa não investigada |
| Testes de fumaça | Proxy HTTPS em `/healthz`, TLS 1.2 ou superior, HSTS, Moodle pelo proxy, Grafana, Prometheus (saúde e alvos ativos), `ldapsearch` da unidade `professores` e MariaDB saudável (perfil leve) |
| Cópia de segurança | Executados o *dump* do banco, `restic backup`, retenção e `restic check` (integridade do repositório). **A restauração não é testada** |
| Tempo de uma pessoa | **Não medido.** Estimado pelo modelo KLM em 16 a 35 minutos (`medicao/klm_estimativa.py`), sem erros humanos |

## 3. Defeitos encontrados na execução e corrigidos

Antes das medições principais (8): provedor Docker 3.0.2 rejeitado pelo OpenTofu 1.13 (faixa 3.x); `memory_swap` gerando diferença
na segunda aplicação; código de saída do plano mascarado pelo *wrapper* do OpenTofu; *locale* do Ansible; modo octal lido como
decimal em `docker_container_copy_into`; cópia de segurança durante a instalação do Moodle (erro 1412); Moodle com erro 500 quando o
`Host` coincidia com o `wwwroot` em modo proxy reverso; scripts sem permissão de execução.
Na replicação (1): gateway das redes não declarado, que quebrava a idempotência com Docker 29.

## 4. Continua sem validação

| Item | Situação |
|---|---|
| HashiCorp Terraform | Não executado (só OpenTofu) |
| `.gitlab-ci.yml` | Definição equivalente mantida como referência; **nunca executada** |
| `.terraform.lock.hcl` | Não versionado; o provedor Docker fica na faixa `>= 3.0.2, < 4.0.0` |
| Retrocompatibilidade com `state` antigo (blocos `moved`) | Não testada com um state real |
| Restauração das cópias de segurança | Não testada |
| Memória real por escola | Estimada por regra; não medida com `docker stats` |
| Execução humana cronometrada | Não feita; só a estimativa KLM |
| Regras de segurança para o provedor Docker (OPA/Conftest) | Não avaliadas |
| Scripts locais `executar_medicao.sh`, `replicacao.sh` e `.ps1` | Do desenho original; **não usados** nas medições apresentadas, que rodaram `executar_cenario.sh` no GitHub Actions |
| Parâmetros de infraestrutura por escola | Derivados por regra do Censo Escolar, não medidos |
| Generalização | Os resultados valem para o ambiente de contêineres controlado, e não para redes escolares reais |

## 5. Histórico: verificação de 29/09/2026 (superada)

Em 29/09/2026, na máquina Windows sem Docker, Terraform nem Ansible, foram executados apenas a geração dos cenários
(`dados/gerar_cenarios.py`, base filtrada de 136.136 escolas, 14 cenários, resultado reprodutível) e testes do código
de análise com dados sintéticos e *stubs*; os arquivos `.tf`, YAML e scripts foram validados só estaticamente.
Nenhuma medição de infraestrutura existia naquela data. Esse estado foi superado pelas execuções no GitHub Actions
descritas acima, a partir de 7/10/2026.

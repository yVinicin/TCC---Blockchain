# ⛓️ TCC — Análise Comparativa de Desempenho dos Mecanismos de Consenso Raft e SmartBFT no Hyperledger Fabric 3.0

> Repositório do Trabalho de Conclusão de Curso em Ciência da Computação pela Universidade Estadual do Oeste do Paraná (UNIOESTE), desenvolvido para avaliar experimentalmente o desempenho dos mecanismos de consenso **Raft** e **SmartBFT** no Hyperledger Fabric 3.0.

![Blockchain](https://img.shields.io/badge/Blockchain-Hyperledger%20Fabric%203.0-2F3134?logo=hyperledger&logoColor=white)
![Benchmark](https://img.shields.io/badge/Benchmark-Hyperledger%20Caliper-orange)
![Monitoring](https://img.shields.io/badge/Monitoring-Prometheus%20%2B%20Grafana-E6522C?logo=grafana&logoColor=white)
![Academic](https://img.shields.io/badge/Trabalho-TCC-blue)

## 📖 Sobre o Projeto

Este repositório contém a infraestrutura experimental, os scripts de execução, as configurações de rede, os relatórios de benchmark e os recursos utilizados no desenvolvimento do Trabalho de Conclusão de Curso intitulado **Análise comparativa de desempenho dos mecanismos de consenso Raft e SmartBFT no Hyperledger Fabric 3.0**.

O objetivo do trabalho é investigar o impacto da utilização de diferentes mecanismos de consenso sobre o desempenho de uma blockchain permissionada, considerando três métricas principais:

- **Vazão (throughput):** quantidade de transações processadas por segundo (TPS).
- **Latência:** para operações de escrita e mistas (`CreateAsset`, `TransferAsset`), o tempo entre a submissão e a confirmação da transação; para `ReadAsset`, o tempo até a resposta da consulta no cliente (`readOnly`), sem commit em bloco.
- **Consumo de recursos computacionais:** utilização de CPU e memória RAM pelos nós da rede.

A pesquisa compara os protocolos em condições normais de operação, submetendo as redes a diferentes cargas de trabalho. O estudo busca identificar os pontos de saturação da infraestrutura e caracterizar o custo computacional associado a cada mecanismo de consenso.

## 🧪 Metodologia Experimental

### Configuração das redes

Foram configuradas duas redes Hyperledger Fabric com topologias equivalentes, diferenciadas pelo mecanismo de consenso utilizado:

- **Raft:** protocolo com tolerância a falhas de parada (CFT — *Crash Fault Tolerance*).
- **SmartBFT:** protocolo com tolerância a falhas bizantinas (BFT — *Byzantine Fault Tolerance*).

Ambas as redes utilizam quatro nós ordenadores (*orderers*) e dois nós pares (*peers*), mantendo a topologia constante para permitir uma comparação controlada entre os protocolos. O *chaincode* utilizado é o `basic` (asset-transfer-basic em Go), no canal `mychannel`, com *state database* LevelDB.

### Cargas de trabalho

Os experimentos utilizam três operações de *chaincode*:

| Operação | Descrição | Patamares de carga |
|---|---|---|
| `CreateAsset` | Escrita de ativos no livro-razão. | 100, 200 e 300 TPS alvo |
| `ReadAsset` | Leitura de ativos. | 100, 200, 300, 400, 500, 600 e 700 TPS alvo |
| `TransferAsset` | Operação de leitura seguida de escrita. | 100, 200 e 300 TPS alvo |

Os maiores patamares foram definidos para identificar a saturação da infraestrutura. Para as operações de escrita e transferência, foi utilizado o alvo de 300 TPS. Para a operação de leitura, a carga foi elevada até 700 TPS, devido à maior capacidade de processamento observada nesse cenário.

Parâmetros de carga do Caliper (matriz principal): **2 workers**, envio em taxa fixa (*fixed-rate*), `txNumber ≈ TPS × 300` (cerca de **300 s** por patamar). Entre operações, a rede é reiniciada (`rede.sh down` + *up*). Antes dos testes de leitura e transferência, o livro-razão é inicializado com 1.000 ativos.

> Scripts e YAMLs de exploração (`caliper-benchmark-saturacao.sh`, `myBenchmark*.yaml`) **não** correspondem à matriz das 10 rodadas descrita abaixo.

### Repetições e análise estatística

Foram realizadas **260 execuções experimentais**, distribuídas igualmente entre os dois protocolos:

- 130 execuções com Raft;
- 130 execuções com SmartBFT;
- 10 repetições para cada patamar de carga de cada operação.

Os relatórios gerados pelo Hyperledger Caliper são utilizados na análise comparativa. Os resultados são avaliados por meio de estatística descritiva, considerando média, desvio padrão, variância e intervalo de confiança de 95%.

Os artefatos em `caliper-relatorios/` e `graficos_python/` (incluindo `estatisticas.txt`) permitem reanalisar os resultados **sem** reexecutar os benchmarks.

### Ferramentas utilizadas

- **Hyperledger Fabric:** plataforma blockchain permissionada.
- **Hyperledger Caliper:** execução dos benchmarks e coleta das métricas de transação.
- **Docker:** execução dos componentes da infraestrutura em contêineres.
- **cAdvisor:** coleta de métricas de utilização de recursos dos contêineres.
- **Prometheus:** armazenamento e consulta de métricas em séries temporais.
- **Grafana:** visualização e análise dos dados de monitoramento.
- **Python:** processamento dos resultados, análise estatística e geração de gráficos.

## 📊 Monitoramento da Infraestrutura

O monitoramento complementa os resultados do benchmark, permitindo relacionar o comportamento das transações ao consumo de recursos computacionais.

| Ferramenta | Finalidade | Porta típica |
|---|---|---|
| cAdvisor | Coletar métricas de CPU e memória RAM dos contêineres. | `8080` |
| Prometheus | Armazenar e disponibilizar as métricas coletadas. | `9090` |
| Grafana | Visualizar o comportamento dos nós durante os experimentos. | `3000` |
| Scripts Python | Processar os dados e gerar gráficos comparativos. | — |

As métricas de utilização de CPU e memória RAM são coletadas durante os testes para investigar as diferenças de custo computacional entre Raft e SmartBFT. Os CSVs em `caliper-relatorios/` já contêm as séries usadas na monografia; o Grafana é auxiliar para visualização ao vivo.

> O script `start-monitoring.sh` inicia **apenas cAdvisor e Prometheus** (imagens pinadas `v0.57.0` e `v2.53.0`). O Grafana **13.0.2** dos experimentos deve ser iniciado **separadamente**. O Prometheus precisa estar na rede Docker `fabric_test` (criada pela test-network) para alcançar orderers/peers; a rede `monitoring` é usada para Grafana ↔ Prometheus/cAdvisor. O *scrape* cobre o orderer principal e os peers; **não** inclui `orderer2`–`orderer4` (CPU/RAM desses nós vêm do cAdvisor).

## 📈 Principais Resultados

Os experimentos demonstraram que os dois protocolos apresentam desempenho semelhante em cargas baixas e intermediárias, mas diferenças mais evidentes surgem próximo à saturação da infraestrutura.

Os principais resultados de vazão observados foram:

| Operação | Raft | SmartBFT |
|---|---:|---:|
| `CreateAsset` | 293,44 TPS | 270,17 TPS |
| `ReadAsset` | 683,21 TPS | 681,37 TPS |
| `TransferAsset` | 293,48 TPS | 273,28 TPS |

*Valores médios observados nos respectivos pontos de saturação.*

A análise também identificou diferenças no consumo de recursos: o SmartBFT apresentou maior custo de processamento de CPU nos nós ordenadores, enquanto o Raft apresentou maior consumo de memória RAM nos cenários avaliados. Sob alta carga, o SmartBFT também apresentou aumento mais acentuado da latência.

Esses resultados evidenciam um *trade-off* entre os mecanismos de consenso, considerando o desempenho observado e as propriedades de tolerância a falhas oferecidas por cada protocolo.

**Limitações importantes:**

- Os experimentos foram conduzidos em condições normais de operação. Não foram realizados testes com injeção de nós maliciosos ou interrupções deliberadas de nós; portanto, os resultados não constituem uma avaliação experimental direta da resiliência a falhas bizantinas.
- Os relatórios do Caliper 0.6.0 apresentam latências Avg/Min/Max com **duas casas decimais** (resolução de **0,01 s**). As estatísticas foram calculadas sobre esses valores já arredondados — cautela especial na interpretação da latência de `ReadAsset`.
- Ambiente em **máquina única** (contenção de recursos); **10 repetições** por patamar; percentuais de CPU podem **exceder 100%** no host com 12 núcleos lógicos.
- Diferença menor de configuração do cliente Caliper: o YAML de rede do Raft inclui Org2; o do SmartBFT, apenas Org1 (impacto de carga considerado baixo).

## 📂 Estrutura do Projeto

```text
TCC---Blockchain/
├── Raft/
│   ├── caliper-workspace/     # Configurações e workloads do Caliper
│   └── raft_network/          # Rede Fabric configurada com Raft
├── SmartBFT/
│   ├── caliper-workspace/     # Configurações e workloads do Caliper
│   └── smartbft_network/      # Rede Fabric configurada com SmartBFT
├── bash-scripts/              # Scripts de gerenciamento e benchmark
├── caliper-relatorios/        # Relatórios e resultados dos experimentos
├── fabric-monitoring/         # Configurações do monitoramento
├── graficos_python/           # Scripts de análise e geração de gráficos
├── install-fabric.sh          # Script de instalação (padrão 2.5.15 — use 3.0.0)
└── README.md                  # Documentação do projeto
```

> **Observação:** a estrutura acima representa a organização lógica do projeto. Os arquivos efetivamente presentes em cada diretório podem variar conforme a versão do repositório. Binários, dependências locais, material criptográfico gerado durante a execução e outros artefatos podem não estar versionados.

## ⚙️ Ambiente Experimental

Os experimentos descritos na monografia foram realizados no seguinte ambiente:

| Componente | Versão ou configuração |
|---|---|
| Sistema operacional | Linux Mint Cinnamon 22.3 |
| Processador | Intel Core i5-1335U |
| Memória RAM | 8 GB |
| Armazenamento | SSD NVMe de 512 GB |
| Docker | 28.0.0 |
| Hyperledger Fabric | 3.0.0 |
| Hyperledger Caliper | 0.6.0 |
| Prometheus | 2.53.0 |
| Grafana | 13.0.2 |
| cAdvisor | 0.57.0 |

Para reproduzir os experimentos, instale as dependências listadas no passo **0** de *Como Executar* (Docker, Go 1.23.x, Node.js, Python 3) e pin o Fabric **3.0.0** — não use o default 2.5.15 do `install-fabric.sh`. A reanálise dos resultados publicados não exige subir a rede.

## 🚀 Como Executar

Há dois caminhos distintos:

| Objetivo | O que fazer |
|---|---|
| **(A) Reanalisar** os resultados da monografia | Usar os artefatos já em `caliper-relatorios/` e `graficos_python/` (passo 9). **Não** exige rede Fabric nem Caliper. |
| **(B) Reexecutar** a matriz experimental | Seguir os passos 0–8 na ordem. Números absolutos de TPS/latência **não** são bit-idênticos em outro hardware; o esperado é reproduzir o método e a tendência. |

Os scripts (`rede.sh`, `caliper-benchmark.sh`, `start-monitoring.sh` etc.) estão em `bash-scripts/` e `fabric-monitoring/` e são **Bash** (Linux ou WSL). No Windows nativo, use WSL2/Linux; paths e Docker Desktop precisam estar alinhados ao ambiente Linux.

### 0. Pré-requisitos

- **Docker** (nos experimentos: 28.0.0) com permissão para criar redes e volumes.
- **Go 1.23.x** (o *chaincode* declara `go 1.23.0` em `go.mod`).
- **Node.js** compatível com Caliper 0.6.0 (LTS recente costuma bastar; confirme com `npm install` nos workspaces).
- **Python 3** + `venv` (análise/gráficos).
- **curl**, utilitários de shell e espaço em disco para imagens Fabric + matriz longa (~horas por protocolo no hardware da monografia).

### 1. Clonar o repositório e alinhar o layout (`~/TCC`)

```bash
git clone https://github.com/yVinicin/TCC---Blockchain.git
cd TCC---Blockchain
```

Os scripts em `bash-scripts/` resolvem o root do repositório a partir da própria localização (`SCRIPT_DIR` → `REPO_ROOT`). Opcionalmente, exporte `REPO_ROOT=/caminho/do/clone` para sobrescrever.

Os exemplos manuais abaixo usam `~/TCC/...` por conveniência. Se preferir esse layout:

```bash
ln -sfn "$(pwd)" ~/TCC
# confira:
ls -la ~/TCC
```

> Em Windows + WSL, o symlink deve existir **dentro** do WSL (`~/TCC` no home Linux), apontando para o clone acessível pelo shell Bash.

### 2. Instalar binários e imagens do Fabric **3.0.0**

O `install-fabric.sh` na raiz **defaulta para 2.5.15**. Para a monografia, force **3.0.0**:

```bash
./install-fabric.sh -f 3.0.0 docker binary
# ou, se preferir o bootstrap oficial Hyperledger com a mesma versão:
# curl -sSL https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh | bash -s -- -f 3.0.0 docker binary
```

Coloque `bin/` e `config/` no `PATH` (ou copie-os para as pastas `test-network` conforme o fluxo Fabric Samples). Confirme:

```bash
peer version    # deve reportar 3.0.0
orderer version
```

**Pin das imagens Docker:** os Compose em `*/test-network/compose/` usam `hyperledger/fabric-{peer,orderer,ca}:latest`. Para reprodução mais fiel, altere para a tag **`3.0.0`** (ou um digest fixo) **antes** de subir a rede, por exemplo:

```bash
# exemplo: trocar :latest por :3.0.0 nos compose usados (raft4 / bft)
grep -R "hyperledger/fabric-.*:latest" Raft/raft_network/test-network/compose \
  SmartBFT/smartbft_network/test-network/compose
```

Puxe as imagens pinadas (`docker pull hyperledger/fabric-peer:3.0.0`, etc.) para não depender do que `:latest` apontar no dia da execução.

### 3. Material criptográfico (`network.sh`) e chaves do Caliper (`priv_sk`)

O material de organizações (**não** versionado no Git) é gerado ao subir a test-network:

- `./network.sh up createChannel` (Raft) ou `./network.sh up createChannel -bft` (SmartBFT) cria `organizations/`, certificados e connection profiles.
- O script do projeto `./bash-scripts/rede.sh raft|smartbft` chama esse fluxo e ainda faz o `deployCC` do *chaincode* `basic` (Go).

Os YAMLs do Caliper apontam chaves com o nome fixo **`priv_sk`**, por exemplo:

- Raft: `.../org1.../msp/keystore/priv_sk` e o equivalente em Org2
- SmartBFT: `.../org1.../msp/keystore/priv_sk`

Após o `up`, o arquivo real no `keystore/` pode ter **outro nome** (hash do cryptogen/CA). Se o Caliper falhar ao carregar a identidade:

```bash
# exemplo Org1 (repita para Org2 no caso Raft)
KS=~/TCC/Raft/raft_network/test-network/organizations/peerOrganizations/org1.example.com/users/User1@org1.example.com/msp/keystore
ls -la "$KS"
# se não existir priv_sk, renomeie/copie a única chave privada:
cp "$KS"/*_sk "$KS/priv_sk"   # ou: mv "$(ls "$KS" | head -n1)" "$KS/priv_sk"
```

Faça o mesmo caminho sob `SmartBFT/smartbft_network/...` antes do benchmark SmartBFT. Alternativa: editar o `path:` nos YAMLs em `*/caliper-workspace/networks/` para o nome real do arquivo.

### 4. Dependências do Caliper

```bash
cd ~/TCC/Raft/caliper-workspace && npm install && cd ~/TCC
cd ~/TCC/SmartBFT/caliper-workspace && npm install && cd ~/TCC
```

### 5. Ambiente Python (gráficos / estatística)

```bash
cd ~/TCC/graficos_python
python3 -m venv venv
source venv/bin/activate
pip install pandas numpy matplotlib scipy beautifulsoup4
cd ~/TCC
```

Não há `requirements.txt` pinado; as versões acima bastam para regenerar a análise a partir dos artefatos publicados.

### 6. Subir a rede Fabric

Um protocolo por vez. Exemplo para Raft (repita com `smartbft` depois, no passo 8):

```bash
./bash-scripts/rede.sh raft
```

`rede.sh` chama o `network.sh` da test-network (gera crypto/orgs se necessário), cria o canal e faz o `deployCC` do *chaincode* `basic` em `mychannel`. Para encerrar: `./bash-scripts/rede.sh down`.

Com a rede no ar, confira o `priv_sk` (passo 3) e a rede Docker `fabric_test` antes do monitoramento.

### 7. Monitoramento (cAdvisor + Prometheus + Grafana à parte)

**Antes** de rodar `start-monitoring.sh`, prepare as redes Docker:

```bash
docker network create monitoring 2>/dev/null || true
# fabric_test costuma ser criada pelo network.sh; confirme:
docker network ls | grep -E 'fabric_test|monitoring'
```

O script resolve `prometheus.yml` via `REPO_ROOT` e cria o volume nomeado `prometheus_data` automaticamente (override opcional: `PROMETHEUS_CONFIG` / `PROMETHEUS_VOLUME`). Tenta `docker network connect monitoring …` e `docker network connect fabric_test prometheus`. Sem `fabric_test` ativa (rede Fabric no ar), o scrape dos hosts `orderer.example.com` / peers falha.

Opcional (binário local Prometheus 2.53.0, não substitui o container do script):

```bash
./fabric-monitoring/install-prometheus.sh
```

Subir cAdvisor + Prometheus:

```bash
./bash-scripts/start-monitoring.sh
```

Portas: cAdvisor `http://localhost:8080`, Prometheus `http://localhost:9090`.

**Grafana 13.x (não sobe no script):** inicie separadamente a versão próxima à dos experimentos (**13.0.2**), por exemplo:

```bash
docker run -d --name grafana -p 3000:3000 --restart unless-stopped grafana/grafana:13.0.2
docker network connect monitoring grafana
```

Configure o *datasource* Prometheus (`http://prometheus:9090` na rede `monitoring`, ou `http://host.docker.internal:9090` / IP do host conforme o seu Docker) e os painéis desejados. Não há export JSON dos dashboards versionado neste repositório; para a monografia, as métricas oficiais de CPU/RAM estão nos CSVs de `caliper-relatorios/`.

### 8. Executar os benchmarks (Raft, depois SmartBFT)

Com a rede e o monitoramento no ar, e as chaves `priv_sk` conferidas:

```bash
./bash-scripts/caliper-benchmark.sh raft
./bash-scripts/rede.sh down

./bash-scripts/rede.sh smartbft
# reconfira priv_sk / redes Docker do Prometheus após o novo up
./bash-scripts/caliper-benchmark.sh smartbft
./bash-scripts/rede.sh down
```

A matriz principal usa 2 workers, *fixed-rate*, `txNumber ≈ TPS × 300` (~300 s por patamar), 10 rodadas e reinício de rede entre operações. Scripts/YAMLs de exploração (`caliper-benchmark-saturacao.sh`, `myBenchmark*.yaml`) **não** são essa matriz.

### 9. Gráficos e reanálise **sem** reexecutar

Os relatórios HTML/CSV e `graficos_python/estatisticas.txt` já publicados permitem regenerar tabelas e figuras **sem** Caliper:

```bash
source graficos_python/venv/bin/activate
python3 graficos_python/latencia.py
python3 graficos_python/throughput.py
python3 graficos_python/recursos.py
python3 graficos_python/eficiencia.py
python3 graficos_python/metricas_estatisticas.py
python3 graficos_python/saturacao_throughput.py
python3 graficos_python/saturacao_latencia.py
```

### Limitações de reprodução

- **Hardware:** a monografia usou um notebook específico (8 GB RAM, i5-1335U). Outra máquina muda contenção, TPS absolutos e latência; compare tendências e método, não bit a bit.
- **Layout `~/TCC`:** opcional para os exemplos manuais do README; os scripts em `bash-scripts/` já resolvem o root do clone sozinhos.
- **Imagens `:latest`** sem pin podem divergir do Fabric 3.0.0 usado em outubro/2026.
- **Grafana** e dashboards não estão automatizados; CPU/RAM da análise estão nos artefatos versionados.
- Latência Caliper com resolução **0,01 s** e demais limitações científicas: ver seção *Principais Resultados*.

## 🎓 Trabalho Acadêmico

**Título:** Análise comparativa de desempenho dos mecanismos de consenso Raft e SmartBFT no Hyperledger Fabric 3.0.

**Autor:** Vinicius Mattos Marcos.

**Instituição:** Universidade Estadual do Oeste do Paraná (UNIOESTE) — Centro de Ciências Exatas e Tecnológicas, Curso de Ciência da Computação.

**Orientador:** Luiz Antonio Rodrigues.

**Ano:** 2026.

## 📚 Referência ao Repositório

O repositório contém os recursos utilizados na execução dos experimentos e na elaboração dos resultados apresentados na monografia.

- **Código-fonte e configurações:** https://github.com/yVinicin/TCC---Blockchain
- **Tema da pesquisa:** avaliação experimental de desempenho de protocolos de consenso em uma blockchain permissionada.
- **Métricas analisadas:** vazão, latência, consumo de CPU e memória RAM.

---

*Este projeto foi desenvolvido para fins acadêmicos, como parte de um Trabalho de Conclusão de Curso em Ciência da Computação.*

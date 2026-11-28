# Skill: Engenheiro de Redes e Segurança (Wireshark MCP)

Skill para o **Claude** que atua como Engenheiro Sênior de Redes e Analista de Cibersegurança (Blue Team / Forense de Redes). Ela analisa capturas de pacotes (`.pcap` / `.pcapng`) usando o servidor **Wireshark MCP** (`tshark`) e entrega relatórios com evidências verificáveis.

## Painel visual (`painel/painel.html`)

Painel interativo em um único arquivo HTML, sem instalação e sem internet. Abra no navegador, arraste um `.pcap`/`.pcapng` (ou clique em **Ver exemplo**). Tudo é processado localmente.

- **Visão geral:** resumo em linguagem simples, número de **ativos na rede** (locais, externos e MACs), linha do tempo, protocolos, maiores conversas, serviços e domínios.
- **Ativos:** tabela de cada IP com tipo, função provável (cliente, serviço, gateway), MAC, volume, pares e protocolos.
- **Pacotes:** cada pacote com a coluna **"O que significa"** (ex.: "Pedido de conexão (SYN)"), busca, filtro por protocolo e botão para copiar o filtro do Wireshark.
- **Alertas:** credenciais em texto claro, protocolos sem criptografia, TLS antigo, port scan, ARP spoofing e DNS suspeito, cada um com **[FATO]/[HIPÓTESE]**, severidade, filtro Wireshark, comando `tshark` e mitigação.
- **Relatório:** botão "Baixar relatório (.md)".

Limites: o painel usa heurísticas e não decifra tráfego criptografado; a skill com o Wireshark MCP faz a análise aprofundada e o painel dá a visão visual. Para capturas muito grandes, a tabela de pacotes mostra os primeiros 100 mil.

## O que a skill faz

- Analisa capturas de rede e diagnostica protocolos e problemas de desempenho.
- Procura ativamente falhas de segurança: credenciais em texto claro, protocolos obsoletos, port scans, ARP spoofing, tunelamento DNS, beaconing, exfiltração e DoS.
- Para **cada achado** entrega: evidência (frames, IPs, portas), **filtro de exibição do Wireshark**, **comando `tshark` equivalente**, impacto e mitigação, para o professor reproduzir e conferir.
- Separa **[FATO]** (comprovado nos pacotes) de **[HIPÓTESE]** (suspeita).
- Classifica por severidade (Crítica, Alta, Média, Baixa, Informativa).

## Estrutura do repositório

```
.
├── README.md
├── skills/
│   └── engenheiro-redes-seguranca/
│       └── SKILL.md                      # a skill
├── painel/
│   └── painel.html                       # painel visual (abrir no navegador)
├── dist/
│   └── engenheiro-redes-seguranca.zip    # pronto para enviar ao Claude
├── exemplos/
│   └── README.md                         # onde obter capturas de teste
└── .gitignore
```

## Requisitos

- [Claude Desktop](https://claude.ai/download) (plano que permita Skills e Conectores/MCP)
- Python 3.10+
- [Wireshark](https://www.wireshark.org/) instalado (fornece o `tshark`, que deve estar no PATH)

## Instalação

### 1. Servidor Wireshark MCP

```bash
pip install wireshark-mcp
wireshark-mcp install      # configura automaticamente os clientes MCP detectados
wireshark-mcp doctor       # diagnostica problemas
```

Reinicie o Claude Desktop. O servidor `wireshark` deve aparecer com as ferramentas disponíveis.

Projeto do servidor: <https://github.com/bx33661/Wireshark-MCP>

### 2. Skill

1. No Claude Desktop, abra **Configurações → Capabilities → Skills** (em algumas versões: *Customize → Skills*).
2. Ative **Code execution** se solicitado.
3. Clique em **Upload skill** e selecione `dist/engenheiro-redes-seguranca.zip`.
4. Ative a skill na lista.

> Os menus podem variar conforme a versão do aplicativo.

## Como usar

**Painel:** abra `painel/painel.html` no navegador e carregue a captura.

**Skill (Claude Desktop):**

Em uma conversa no Claude Desktop, informe o caminho de uma captura e peça, por exemplo:

> Analise a captura `C:\capturas\trafego.pcap` e faça uma análise completa de segurança.

Outros pedidos úteis:

- "Há credenciais em texto claro nessa captura? Mostre os filtros para eu conferir no Wireshark."
- "Essa captura tem sinais de port scan ou ARP spoofing?"
- "Faça um diagnóstico de desempenho TCP desta captura."

## Verificando os resultados

Todo achado vem com um filtro de exibição. Para conferir:

1. Abra o mesmo `.pcap` no Wireshark.
2. Cole o filtro na barra de filtros e pressione Enter.
3. Compare os frames exibidos com a evidência do relatório.

Ou use o comando equivalente: `tshark -r captura.pcap -Y "<filtro>"`.

## Solução de problemas

| Problema | O que fazer |
|---|---|
| Servidor `wireshark` não aparece | Rode `wireshark-mcp doctor` e reinicie o Claude Desktop |
| `tshark` não encontrado | Instale o Wireshark e confira se o `tshark` está no PATH |
| Upload da skill falha | Confirme que o `.zip` contém a pasta `engenheiro-redes-seguranca/` com o `SKILL.md` dentro |
| Nome de ferramenta não existe | A skill orienta o Claude a usar a ferramenta equivalente; confira a lista de ferramentas do servidor |

## Uso ético

Use **apenas** com capturas de laboratório, de redes próprias ou com autorização expressa. A skill é defensiva e educacional e recusa pedidos de ataque ou invasão.


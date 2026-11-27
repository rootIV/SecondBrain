---
title: Aika OG - Mapa de assembly do cliente e captura
tags:
  - project/aika-og
  - reverse-engineering
  - assembly
  - network
updated: 2026-11-27
---

# Aika OG - Mapa de assembly do cliente e captura

Registro de interoperabilidade para retomar a investigação no Ghidra e conferir os contratos usados pelo GameServer. Os endereços abaixo são VAs de executáveis x86 com image base `0x00400000`. Compare a SHA-256 antes de usar um endereço em outro build.

## Executáveis e evidências

| Executável | SHA-256 | Evidência |
| --- | --- | --- |
| OG em `D:/aika/Aika OG/AikaClient.exe` | `1be9b33650bfb2b481ecf56953e9f1a245bb1ac28903793a5bfddc3bcc28b158` | Hash e instruções nas âncoras abaixo reconferidos em 27/11. |
| Oficial em `D:/CBMgames/AikaOnlineBrasil/AIKABR.exe` | `08617b35de1beaefcf12f4d00e1e8a53b8f5eb4e4a995ae2f72f301d6a7e7412` | Importações conferidas no projeto `artifacts/official-transport-inventory-20261127/AikaBRTransport.gpr`. |
| OG da análise de inventário de 25/11 | `ee5b3e00918b41c68f25c97cee4bd5d28424bbd8ade7fffdb133ee5cfc21522a` | Exports `.asm` e `.c` em `artifacts/relic-interaction-20261125/native/`. |

Os caminhos `artifacts/` e `docs/` nesta nota são relativos a `C:/Projects/aika-og`.

## Guardas e pedras no OG

O consumidor de aparição `0x0349` copia o byte `+0x1ED` (493) do pacote para o tipo interno do ator em `+0x1D6`. A rotina da faixa de alvo em `0x0050DB90` permite a passagem pelo ramo que exibe buffs se o campo `+0x134` é zero ou se o tipo é `0x0C` ou `0x0D`. Para os NPCs defensores com o campo `+0x134` preenchido, o tipo `0x0C` abre esse ramo. `Body` é um campo distinto e continua responsável pela apresentação do nome.

```asm
0049CE77  mov  al, byte ptr [edi + 0x1ed]
0049CE7D  mov  byte ptr [esi + 0x1d6], al

0050DB9A  cmp  word ptr [eax + 0x134], 0
0050DBA2  je   0x0050DBC6
0050DBA4  mov  al, byte ptr [eax + 0x1d6]
0050DBAA  cmp  al, 0xc
0050DBAC  je   0x0050DBC6
0050DBAE  cmp  al, 0xd
0050DBB0  je   0x0050DBC6
```

O cliente calcula o prazo em `0x004AADDF`–`0x004AAE06`. O resultado em milissegundos precisa ser positivo em 32 bits com sinal. Um prazo Unix muito distante pode transbordar e cair no descarte do ícone. O GameServer conserva os efeitos permanentes e envia uma janela visual renovável de sete dias nos pacotes `0x0349` e `0x016E`.

```asm
004AADDF  mov   eax, dword ptr [eax + edi*4 + 0x84]
004AADE6  sub   eax, dword ptr [esp + 0xd0]
004AADED  sub   eax, dword ptr [0x323ce24]
004AADF7  imul  eax, eax, 0x3e8
004AAE04  test  eax, eax
004AAE06  jle   0x004AB12B
```

O servidor vincula o nível do buff do guarda ao da pedra. As famílias Lv.1–4 das pedras estão em `8539–8550` e as dos guardas em `8551–8562`. A aparência das pedras conserva a aura. A faixa de ícones é destinada aos guardas. Em Amarkand, os três tooltips confirmaram Fúria `8554`, Proteção `8562` e Defesa `8558`. A atribuição por posição permanece pendente para Mirza e Zeelant. Evidências em `docs/operations/DEVIR-CAPTURE-2026-11-25.md` e `docs/operations/GUARDS-SAVEPOINT-CASH-2026-11-26.md`.

## Outras âncoras do cliente OG

| Tema | VA | Contrato e fonte |
| --- | --- | --- |
| Inventário e configuração | `0x00406AD0` e `0x00560C70` | Leitura e gravação de `config.txt` tratam `ChangeBottomUI` e `PartyUI`. O build de 25/11 não tem consumidor de `InvenUI`. Exports `00406ad0.asm/.c` e `00560c70.asm/.c`. |
| Pran no HUD | `0x004E5800` | O consumidor de `0x0907` (1280 bytes) oculta a barra quando o nome da Pran vem vazio. Ver `docs/operations/PRAN-LIFECYCLE-2026-11-26.md`. |
| Cabeleireiro da Pran | `0x004DC573` e `0x004ED89C` | Referências aos recursos `UI/PranHair.bin` e `UI/PranHairCamAction`. O código Delphi registra `0x0310` com DWORD 12 na abertura. A compra e a persistência do penteado seguem em aberto. |
| HUD de relíquias | `0x004B6233` | No binário OG conferido, `jmp 0x004B6248` pula a requisição automática `0x0F79` ao receber `0x0136`. `U` mantém a consulta explícita. Ver `docs/operations/RELIC-LIVE-FOLLOWUP-2026-11-24.md`. |
| Títulos conquistados | `0x0054A060` e `0x00548EC0` | `0x0186` carrega o bitmap. `mov ecx, 0x20` e `rep movsd` copiam 128 bytes a partir de `+0x0C` do pacote. `0x017E` atualiza progresso. Contrato corrigido em 25/11. |

Para o inventário, a opção de menor impacto é uma janela própria agrupando `0–119` e preservando `120–125` para os seis descritores de bolsa. Os 126 registros são serializados no `0x0925` antes do ouro. A expansão para 140 espaços exige versionar o layout e validar os índices usados no arraste `0x070F` e na lixeira `0x032C`, com dados de personagens existentes. Ver `docs/operations/INVENTORY-UI-FEASIBILITY-2026-11-25.md`.

## Transporte oficial e cobertura da coleta

O Ghidra registrou `WSOCK32!WSAAsyncSelect`, `WS2_32!WSASend`, `WININET!InternetSetOptionA` e `IPHLPAPI!GetAdaptersInfo`. O executável tem seções `.vm_sec`, `.winlice` e `.boot` e uma tabela visível de importações reduzida. A análise estática confirmou as importações. A conexão estabelecida e os frames aceitos são a evidência do transporte em uso na sessão. O relatório está em `artifacts/official-transport-inventory-20261127/official-imports.txt`.

| Coleta | Resultado confirmado |
| --- | --- |
| PktMon de 25/11 às 19:29 | 372 eventos de saída, zero entrada no arquivo e avanço de 10.776 bytes no ACK do mesmo fluxo. |
| NDIS de 27/11 em Regenshein | TCP IPv4 na porta 8822. A amostra completa teve 120 segmentos de entrada, 20.808 bytes e 299 frames aceitos pelo decodificador atual. Apareceram 20 frames `0x3049/512`, com zero NPCs e mobs no catálogo da amostra. |
| Coletar-Mundo às 00:48 de 27/11 | Modo padrão, 434 pacotes e 8.332 bytes de saída, 160 frames de saída e zero bytes de entrada. Nenhum guarda, pedra ou buff identificado em Mirza ou Zeelant. |

Para voltar a observar os defensores, iniciar `Coletar-Devir.cmd ndis` antes de entrar no alcance. A interface captura servidor → cliente e processa a saída ao pressionar `Q` ou ao terminar o prazo. Verificar `status.json` e os registros `devir-events.jsonl` e `devir-latest.json` na subpasta `ndis-*`. Os resumos persistidos registram transporte e layouts. O tráfego bruto fica em `artifacts/`.

- **Mirza** tem sete Guardas Combatentes já importados da captura histórica de outubro. Essa evidência cobre esses sete registros. A associação dos guardas restantes e dos buffs requer nova coleta.
- **Zeelant** tem templo `3339` em `(2236, 944)` e pedras `2913–2915` da referência local. Os guardas seguem pendentes de captura oficial.

As evidências, os testes de replay e os estados em aberto estão em `docs/operations/OFFICIAL-COLLECTOR-NDIS-2026-11-27.md`, [[Aika OG - Reliquias 2026-10-21]], [[Aika OG - PacketDispatcher e Protocolo]] e [[Knowledge Debt]].

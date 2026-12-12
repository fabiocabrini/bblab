# Histórico de versões

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versões seguem [SemVer](https://semver.org/lang/pt-BR/).
O portal tem a sua própria versão e cada simulador também (mostrada na barra do topo e no rodapé dele).

## [1.11.0] — 2026-12-11

### Redes de Computadores
- **Modelo OSI × pilha TCP/IP · Encapsulamento** — 1.0.0 (6 experimentos), primeiro da categoria. As sete camadas do OSI lado a lado com o TCP/IP de 4 camadas (RFC 1122) e de 5 camadas; uma requisição HTTP, HTTPS (TLS 1.3), uma consulta DNS (UDP) ou um ping (ICMP) desce a pilha do emissor, passa por switch e roteador (ou só switch, ou cabo direto) e sobe a do receptor.
  - A cada passo: a PDU com os cabeçalhos na cor da camada, os campos de cada cabeçalho, o preâmbulo e os bits na camada Física, tamanho, bytes de cabeçalho e eficiência.
  - O roteador troca o quadro e os MACs, decrementa o TTL e recalcula o checksum do IP; os IPs seguem iguais de ponta a ponta.
  - Mapa OSI × TCP/IP com ficha de cada camada, tabela de diferenças entre os modelos, teste rápido com 20 perguntas e glossário. Links diretos para os experimentos (`#perfil=…&caminho=…&passo=N`).

### Portal
- O resumo de Redes passa a citar o modelo OSI.

## [1.10.0] — 2026-12-11

### Portal
- Botão **◐ tema claro/escuro** na barra do topo de todos os simuladores e documentações. A escolha fica guardada no navegador e vale para todas as páginas do B&BLab; sem escolha, cada página segue o tema do sistema. No Confluência, o botão da barra substitui o que ficava junto de "Reiniciar".

### Redes de Computadores
- **Switch Ethernet · Tabela CAM** — 1.1.0, **IP · Fragmentação e PMTUD** — 1.7.0, **OSPF** — 1.1.0, **TCP · Janela deslizante** — 1.1.0 e **TCP · Controle de congestionamento** — 1.1.0: atendem ao botão de tema (antes só seguiam o tema do sistema); canvas e gráficos trocam de cor na hora.
- **Dijkstra · Aula interativa** — 1.1.0: tema escuro novo, incluindo o mapa das cidades e o grafo do passo a passo.

### Sistemas Embarcados
- **C · Operadores bit a bit (ENADE 2023)** — 1.1.0: tema claro novo (antes só escuro), com cores de sintaxe próprias.

### Sinais e Sistemas
- **Série de Fourier · Onda quadrada** — 1.1.0: tema claro novo (antes só escuro); o gráfico usa as cores do tema.

## [1.9.0] — 2026-12-11

### Data Spaces (categoria nova)
- **Confluência · Data space de cidades inteligentes** — 1.0.0 (11 experimentos). Três cidades fictícias (Vale Verde, agrícola; Nova Forja, industrial; Porto Aurora, portuária), uma universidade, uma startup e um intruso compartilham dados num data space Gaia-X com o FIWARE Data Space Connector.
  - Sete missões guiadas: o jeito antigo (planilha por e-mail), a entrada no data space (DID, notário e compliance Gaia-X, credencial do consórcio), o corredor logístico verde, a crise hídrica com acesso de emergência que expira, a merenda rastreável com selo verificável, a pesquisa em saúde com LGPD e seis ataques barrados em pontos diferentes.
  - Esteira com as nove verificações de cada pedido, laboratório para montar pedidos e ataques, editor da política ODRL do dono, contratos com revogação, log de uso, componentes do conector acendendo a cada passo e o conteúdo de cada mensagem (DCAT, VP, DSP, decisão do OPA, NGSI-LD, recibos).

### Portal
- A apresentação e a descrição da página passam a citar os data spaces.

## [1.8.0] — 2026-12-11

### Portal
- Nova faixa **Ferramentas**, no fim da página e separada dos simuladores: ambientes reais para praticar o que os simuladores mostram. Não entram na contagem de simuladores e abrem o repositório no GitHub.
  - **FIWARE Made Simple**: a plataforma FIWARE completa num único docker-compose (externo, em inglês, licença MIT).
- Smart Lamp e Flux.io ganham o link "Na plataforma real" no cartão e o botão "Plataforma real" na barra do topo.

## [1.7.1] — 2026-12-11

### Portal
- Textos da página inicial revistos: saiu "câmera lenta" da apresentação e do resumo de Redes; a apresentação e a descrição da página passam a citar a Internet das Coisas.

## [1.7.0] — 2026-12-11

### Portal
- Logo do B&BLab no cabeçalho do portal (versão horizontal para fundo escuro) e no README (versão empilhada).
- Favicon e ícone de atalho (celular) em todas as páginas; imagem de compartilhamento para redes sociais e WhatsApp.
- Frasco do B&BLab na barra do topo dos simuladores e das documentações; cabeçalho e barra no azul-marinho da marca.

## [1.6.1] — 2026-12-08

### Internet das Coisas
- **Flux.io** — 1.2.1: correções no alarme.
  - A mangueira da rotina disparava o gatilho 2 (cerca de 13 vezes por dia), e o gatilho 3 fechava o registro geral com qualquer uso de água depois do alarme. Agora o gatilho 2 pede 15 min seguidos, a rotina faz uma pausa de 1 min entre dois usos, e o gatilho 3 só fecha o registro se a causa do alarme continua. Alarme ligado por uma pessoa nunca fecha o registro.
  - Com o registro fechado, o alarme ficava ligado para sempre. Agora o gatilho 4 o desliga depois de 5 min de vazão zero, e o registro continua fechado até alguém inspecionar.
  - Margem do gatilho 5 passou para 50% + 20 L (cerca de um alarme falso a cada 140 dias na rotina simulada).

## [1.6.0] — 2026-12-08

### Internet das Coisas
- **Flux.io** — 1.2.0 (12 experimentos).
  - Chuveiro, pia, privada, lavanderia e jardim no desenho da instalação, todos depois de um único medidor e do registro geral. Três vazamentos com marcas diferentes no total: chuveiro pingando (2 L/min contínuos), privada vazando (6 L a cada 12 min) e torneira gotejando (0,4 L/min, abaixo do que o sensor mede).
  - Gatilho 5, consumo acima do histórico: o agente lê no STH-Comet o consumo por hora dos 7 dias anteriores e liga o alarme quando horas cheias seguidas passam do maior consumo daquela hora na semana mais uma margem ajustável. O simulador abre com 7 dias de histórico.
  - O agente arrisca a origem pelo formato da última hora (contínuo ou picos regulares) e responde no chat "o consumo está normal?" e "onde está o vazamento?".
  - Correção: o agente não analisa mais uma leitura feita antes de um avanço rápido.
  - Experimentos novos: A privada que ninguém vê e Dia contra noite.

## [1.5.0] — 2026-12-08

### Internet das Coisas
- Gêmeo digital da vazão renomeado para **Flux.io** — 1.1.0 (10 experimentos).
  - Chat com o agente de IA: perguntas sobre vazão, válvula, alarme, volume, consumo, média, pico, histórico e vazamento, e ordens como "feche a válvula". Cada resposta sai de uma consulta ao Orion ou ao STH-Comet (lastN ou agregado por hora), mostrada no diagrama e em Mensagens com a resposta JSON, e traz a fonte; o agente avisa quando o dado está velho, quando falta histórico e quando o comando foi confirmado mas o estado ainda não mudou.
  - Cartão Gatilhos dos alertas: os quatro gatilhos do agente (vazamento noturno, consumo alto, alarme sem efeito e tudo parado) com limites, janelas e liga/desliga ajustáveis, também pelo chat, e o limite do alarme local do ESP32 (edge).
  - Mensagens em largura total, com a lista ao lado do conteúdo.
  - Experimentos novos: Conversando com o agente e Ajustando os gatilhos.

## [1.4.0] — 2026-12-08

### Internet das Coisas
- Smart Lamp · FIWARE Made Simple — 1.0.0 (10 experimentos). O exemplo de ponta a ponta do repositório FIWARE Made Simple: a collection do Postman (pastas 0 a 6) executada contra uma plataforma simulada, o diagrama de arquitetura com a telemetria de 1 a 6 e o comando de A a E, o firmware do ESP32 (LDR e LED) com monitor serial, `mosquitto_sub`, log do IoT Agent e o `dashboard.py` lendo o STH-Comet. Respostas, erros e logs seguem o formato capturado da plataforma real; tour guiado de 13 passos.

## [1.3.0] — 2026-12-08

### Internet das Coisas (categoria nova)
- Gêmeo digital da vazão · ESP32 e FIWARE — 1.0.0 (8 experimentos). Medidor de vazão com ESP32 publicando por MQTT no FIWARE Made Simple; a instalação física (edge) e o gêmeo digital (aplicação) lado a lado, com os componentes do FIWARE no meio, mensagens reais em cada salto, cinco falhas injetáveis, níveis modelo/sombra/gêmeo, agente de IA que envia comandos de volta (autônomo ou com aprovação humana) e tour guiado de 17 passos.

## [1.2.5] — 2026-12-08

### Sistemas Embarcados
- Calculadora renomeada para **B&BLab Calc 4004** — 1.3.2: novo nome no título, no cabeçalho, na ajuda, no firmware e no README; "MCS-4" fica só como nome técnico da família de chips da Intel.

## [1.2.4] — 2026-12-08

### Sistemas Embarcados
- Calculadora MCS-4 — 1.3.1: os números do quadro CONTADORES não saem mais da caixa (quadro mais largo, valores alinhados à direita, contagens acima de 10 milhões abreviadas e tempo longo em min/h).

## [1.2.3] — 2026-12-08

### Sistemas Embarcados
- Calculadora MCS-4 — 1.3.0: interface revisada para o aluno acompanhar uma tecla do começo ao fim.
  - A calculadora fica fixa na tela ao rolar; em notebooks e projetores, firmware e RAM aparecem lado a lado logo abaixo do diagrama.
  - RAM, ROM, Registro e Mapa de E/S passam a ficar em abas ao lado do firmware.
  - Quadro que mostra em que ponto está a tecla apertada e botões "Avançar até o firmware achar a tecla" e "Avançar até terminar a tecla".
  - Registro com filtro (só eventos ou todas as instruções); os eventos de teclado e do 4003 ficam destacados.
  - No celular, o diagrama rola para o lado em tamanho legível; ajuda explica a chave OFF/ON e o acompanhamento em câmera lenta.
  - Experimento 3 reescrito com o botão novo (corrige a ordem de `KBP` e `TECLA`).

## [1.2.2] — 2026-12-08

### Sistemas Embarcados
- Calculadora MCS-4 — 1.2.0: a chave OFF/ON funciona de verdade (desligada, a CPU para, a RAM e o visor se apagam e as teclas não respondem; ao ligar, o 4004 recomeça do endereço 0x000). Plaqueta só com "B&BLab 4004 · by Cabrini".

## [1.2.1] — 2026-12-08

### Sistemas Embarcados
- Calculadora MCS-4 — 1.1.0: visual de calculadora de bolso retrô B&BLab (caixa preta, visor de LED vermelho, teclas ovais, chave OFF/ON que reinicia a calculadora). Operações e firmware sem mudança.

## [1.2.0] — 2026-12-08

### Sistemas Embarcados
- Calculadora MCS-4 · 4004, 4001, 4002 e 4003 — 1.0.0 (10 experimentos). Calculadora de quatro operações com teclado no estilo da calculadora do celular, visor de 7 segmentos multiplexado pelo 4003 e firmware em assembly editável.

## [1.1.0] — 2026-12-03

Simuladores anteriores trazidos para o portal, com documentação no formato da série.

### Portal
- Nova categoria **Sinais e Sistemas**.
- Redes de Computadores agora em ordem de camada: enlace, rede, transporte e nuvem.
- Cartões para aulas interativas (sem documentação separada, porque a própria página já explica).

### Redes de Computadores
- IP · Fragmentação e PMTUD — 1.6.0 (7 experimentos)
- OSPF · Estado de enlace e Dijkstra — 1.0.0 (6 experimentos)
- Dijkstra · Aula interativa — 1.0.0

### Sistemas Embarcados
- C · Operadores bit a bit (ENADE 2023) — 1.0.0 (6 experimentos). Corrigido: digitar `b = 0` fazia o simulador usar `b = 1`.

### Sinais e Sistemas
- Série de Fourier · Onda quadrada — 1.0.0 (5 experimentos)

## [1.0.0] — 2026-12-03

Primeira versão pública do **Bits&Bytes · B&BLab**.

### Portal
- Página inicial com os simuladores organizados por categoria, licença CC BY-NC-ND 4.0 e instruções de citação.
- Barra do B&BLab no topo de cada simulador e documentação, com versão e botão **Documentação**.

### Redes de Computadores
- TCP · Janela deslizante e controle de fluxo — 1.0.0
- TCP · Controle de congestionamento — 1.0.0
- Switch Ethernet · Tabela CAM — 1.0.0
- Daemon × Container na nuvem — 1.0.0
- Documentação dos quatro no mesmo formato do manual do Intel 4004 (teoria, guia e experimentos em cartões com link direto para o simulador).

### Sistemas Embarcados
- Intel 4004 · O primeiro microprocessador — 1.0.0, com o manual "Assembly do 4004 para Leigos" (13 experimentos).

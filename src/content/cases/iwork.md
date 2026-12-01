---
title: iWorkOS
order: 0
year: "2026"
tags: ["Web App", "SaaS", "Dashboard"]
summary: Sistema de ordens de serviço de uma assistência técnica Apple. Abrir uma OS levava cerca de 8 minutos no sistema antigo e hoje leva 2 min 46 s, medido no uso real.
cover: ../../assets/images/iwork.png
detailCover: ../../assets/images/iwork/capa.png
behance: https://www.behance.net/gallery/259305535/iWorkOS-Sistema-de-ordens-de-servico
role: Product Designer + build
duration: 7 semanas em uso
tools: Figma · Next.js · PostHog
metrics:
  - value: "2 min 46 s"
    label: para abrir uma ordem de serviço, contra cerca de 8 minutos no sistema antigo
  - value: "96%"
    label: das OS abertas em menos de 8 minutos, todas salvas na primeira tentativa
  - value: "358"
    label: visitas de clientes à página de acompanhamento do reparo, em 7 semanas
sections:
  - label: Contexto
    title: Oito minutos para abrir uma ordem de serviço.
    body: "A iWorkOS é a plataforma interna de uma assistência técnica Apple. No sistema antigo, abrir uma ordem de serviço levava cerca de 8 minutos. As informações ficavam espalhadas, os prazos dependiam da memória da equipe e o cliente precisava ligar para saber como estava o aparelho."
    image: ../../assets/images/iwork/problemas.png
  - label: Processo
    title: Do balcão ao sistema no ar.
    body: "Desenhei e desenvolvi o produto de ponta a ponta. O fluxo da ordem de serviço veio primeiro, a biblioteca de componentes no Figma virou as telas do sistema, e o uso real passou a ser medido desde as primeiras semanas."
    image: ../../assets/images/iwork/abordagem.png
    steps:
      - icon: briefing
        title: Rotina da assistência
        body: O ponto de partida foi o atendimento no balcão. Abrir a OS era o momento mais lento do dia e o que mais segurava a fila.
        decision: "Começar pela ordem de serviço: todo o resto do sistema nasce dela."
      - icon: arquitetura
        title: Um fluxo único
        body: Abertura, orçamento, reparo e entrega seguem a mesma sequência de sete status, cada um com a sua cor.
        decision: Equipe e cliente veem a mesma linha do tempo, sem versões diferentes da história.
      - icon: ui
        title: Biblioteca e telas
        body: "Variáveis de cor, estilos de texto e componentes no Figma: menu, selos de status, tabela de OS e linha do tempo. A partir deles saíram 22 telas, de computador e de celular."
        decision: Toda OS nasce do mesmo formulário, com os mesmos campos e o mesmo checklist de entrada.
      - icon: pesquisa
        title: Medir o uso real
        body: O sistema registra o tempo de cada abertura de OS, do formulário aberto ao clique em salvar, além das visitas dos clientes à página de acompanhamento.
        decision: Usar a mediana, não a média, para um formulário esquecido aberto não distorcer o número.
  - label: Solução
    title: Tudo o que a assistência precisa, em um só lugar.
    body: "Ordens de serviço, clientes, agenda, estoque, garantias, financeiro e WhatsApp no mesmo sistema. A cada mudança de status o cliente recebe um aviso e acompanha o reparo por um link, sem instalar nada. Cada OS paga vira um lançamento no financeiro, já com a taxa da maquininha e o custo das peças."
    image: ../../assets/images/iwork/solucao.png
  - label: Resultados
    title: Quase três vezes mais rápido no balcão.
    body: "Os números vêm do uso real, medido com PostHog. O tempo do sistema antigo é uma estimativa da equipe."
    card:
      tag: Uso real
      title: De cerca de 8 minutos para 2 min 46 s.
      body: "Foram 100 ordens de serviço criadas no período, 83 delas com o tempo medido. O tempo de abertura caiu 65%, e a equipe usa o sistema também no celular, direto no balcão."
      stats:
        - value: "8 min"
          label: Antes
          tone: warn
        - value: "2:46"
          label: Agora
          tone: good
        - value: "−65%"
          label: Tempo de abertura
          tone: good
        - value: "28%"
          label: Do uso no celular
      phone: ../../assets/images/iwork/phone.png
gallery:
  - image: ../../assets/images/iwork/tela-01.png
  - image: ../../assets/images/iwork/tela-02.png
  - image: ../../assets/images/iwork/tela-03.png
  - image: ../../assets/images/iwork/tela-04.png
  - image: ../../assets/images/iwork/celular.png
    wide: true
---

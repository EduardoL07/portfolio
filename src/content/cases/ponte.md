---
title: Ponte
order: 0
year: "2026"
tags: ["Web App", "IA", "WhatsApp"]
summary: Agente de IA no WhatsApp que manda a primeira mensagem, responde, qualifica e chama o dono na hora certa. Da pesquisa ao produto no ar, feito para quem vende sozinho.
cover: ../../assets/images/ponte.png
detailCover: ../../assets/images/ponte/capa.png
# A capa (home e página do case) é a logo animada em loop, no lugar da imagem
coverAnimated: ponte
role: Product Designer + build
duration: 1 semana + piloto
tools: Figma · Python · Vercel
metrics:
  - value: "68"
    label: negócios abordados no piloto real, em 3 dias
  - value: "~19%"
    label: de respostas humanas à primeira mensagem (47% aparentes, o resto era robô)
  - value: "7 dias"
    label: da pesquisa ao painel publicado, com 29 telas e 42 arquivos de teste
sections:
  - label: Contexto
    title: Todo mundo vende pelo WhatsApp. Quase ninguém consegue responder.
    body: "82% dos pequenos negócios vendem pelo WhatsApp, mas 90,8% usam o canal só para atender quem chama. Quem trabalha sozinho não tem tempo de puxar conversa, responder rápido e fazer follow-up. As ferramentas do mercado são feitas para equipes, só respondem e nenhuma mostra o risco de bloqueio do número. A Ponte nasceu de uma dor minha de prospecção e virou um produto no ar."
  - label: Processo
    title: Da pesquisa ao código, em uma semana.
    body: "Fiz tudo sozinho, do levantamento de mercado ao painel publicado: a pesquisa virou princípios de interface, os princípios viraram tokens e telas, e as telas viraram o produto testado com leads reais."
    steps:
      - icon: pesquisa
        title: Pesquisa e matriz CSD
        body: Levantei números do mercado (Sebrae, Forbes), comparei 10 ferramentas e organizei certezas, suposições e dúvidas numa matriz CSD. O que estava em suposições virou teste no piloto.
        decision: "Fazer o contrário do mercado: a IA puxa a conversa, freia sozinha e passa para uma pessoa com o motivo."
      - icon: arquitetura
        title: Fundações e marca
        body: "99 variáveis em três coleções, com modos claro e escuro, 13 estilos de texto e 13 componentes com variantes. Brandbook com símbolo, cores, tom de voz e motion."
        decision: Violeta para a IA e a marca; laranja só quando há uma pessoa na história.
      - icon: ui
        title: Telas e fluxo da conversa
        body: "Cinco telas desktop e sete mobile: início, conversas, funil, simulador e configurações. As ações da IA aparecem como chips no meio da conversa, e as regras ficam antes da IA, não dentro dela."
        decision: "A tela inicial mostra primeiro quem está esperando uma pessoa, não um dashboard."
      - icon: briefing
        title: Build e piloto
        body: Os tokens viraram CSS com os mesmos nomes, o painel foi implementado em FastAPI e publicado na Vercel, com testes e verificação a cada push. Depois, a primeira mensagem foi enviada para 68 negócios reais.
        decision: "Medir resposta humana, não resposta: a taxa de 47% escondia robôs de boas-vindas."
  - label: Solução
    title: Uma IA que puxa a conversa e sabe a hora de chamar você.
    body: "A Ponte dispara a primeira mensagem em ritmo humano (30 por dia, espera aleatória, só em horário comercial), responde no tom do negócio, qualifica com uma pergunta por vez e marca reunião. Preço, reclamação ou pedido de pessoa: a IA para, avisa o dono no WhatsApp e ele assume com um clique. Um freio contra bloqueio pausa tudo sozinho e a saúde do número fica sempre à vista."
    card:
      tag: Piloto real
      title: 47% de resposta parecia ótimo. Até separar robô de gente.
      body: "Em três dias, 68 negócios de São Paulo receberam a primeira mensagem. Dos 32 que responderam, a maioria era mensagem automática de boas-vindas, menu ou horário. As respostas humanas foram 13, e 6 delas sem interesse. A mensagem foi reescrita: mais curta, uma pergunta de fato, fácil de responder."
      stats:
        - value: "68"
          label: Abordagens
        - value: "47%"
          label: Alguma resposta
          tone: warn
        - value: "~19%"
          label: Resposta humana
          tone: good
        - value: "4"
          label: Interesse real
      phone: ../../assets/images/ponte/solucao-phone.png
  - label: Resultados
    title: Produto no ar e um piloto que mudou a abordagem.
    body: "Em uma semana o painel estava publicado com 29 telas, 42 arquivos de teste e planos de assinatura. O piloto mostrou que a métrica bonita não era a métrica certa, e a primeira mensagem, o playbook e a tela de conversas mudaram a partir disso. A Ponte está em uso na minha própria prospecção, e a nova abordagem segue sendo medida."
gallery:
  - image: ../../assets/images/ponte/tela-01-light.png
    imageDark: ../../assets/images/ponte/tela-01-dark.png
  - image: ../../assets/images/ponte/tela-02-light.png
    imageDark: ../../assets/images/ponte/tela-02-dark.png
  - image: ../../assets/images/ponte/tela-03.png
    wide: true
---

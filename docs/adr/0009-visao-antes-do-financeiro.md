# ADR 0009 — Visão computacional antes do financeiro, começando por imagens

**Status:** Proposta · **Data:** 07/12/2026

## Contexto

O plano original (`08-planejamento.md`) entrega primeiro o controle financeiro (fatias 0 a 8) e deixa a análise de vídeo para a v2. Desde então, três coisas pesaram:

- **A dor maior está na conferência das câmeras.** Ela toma várias horas dos donos (`02-discovery.md`), e uma carga perdida é dinheiro que não volta. A planilha de Excel, por pior que seja, ainda funciona.
- **O risco técnico maior também está na visão.** Não se sabe se o gravador permite acesso automático aos vídeos, nem se as imagens servem para reconhecer o tipo de caminhão. Descobrir isso cedo é mais barato do que descobrir depois de construir o financeiro inteiro.
- **O desenvolvedor quer priorizar o aprendizado em Machine Learning** neste momento, assim como a ADR 0002 já considerava o aprendizado na escolha da stack.

O acesso automático ao gravador ainda não foi testado (o modelo não foi identificado), e a draga está parada pelas chuvas. Vídeos novos não terão caminhões.

## Decisão

1. **A parte de visão computacional começa antes do financeiro**, num repositório próprio, o [Video_Monitoramento_ML](https://github.com/fagdlacerda/Video_Monitoramento_ML), separado do backend, como a ADR 0001 já previa para o serviço de vídeo.
2. **Começa por imagens paradas, não por vídeo.** Cada exemplo é uma imagem da câmera de saída, rotulada à mão. Vídeo vira "extrair imagens de um vídeo" depois, quando o acesso ao gravador estiver resolvido.
3. **A primeira entrega não fala com o backend.** Ela é um pipeline offline: entra uma pasta de imagens, sai uma resposta por imagem, com métricas de acerto. A integração com a API (criar cargas pendentes) fica para quando o financeiro existir.

## Alternativas consideradas

- **Manter a ordem original (financeiro primeiro):** menor risco de produto, mas adia a parte de maior valor e de maior incerteza. Leva semanas até chegar em qualquer coisa de IA.
- **Começar direto pelo vídeo:** é o formato final, mas exige resolver antes o acesso ao gravador, o rastreamento de objetos entre quadros e o volume de dados. Com imagens, o problema central (reconhecer caminhão e tipo) é atacado sozinho, com muito menos peças.
- **Fazer as duas frentes ao mesmo tempo:** um desenvolvedor, no tempo livre. Duas frentes pela metade não ajudam ninguém.

## Consequências

- O financeiro (v1 do PRD) é adiado. A planilha continua sendo usada até lá.
- A visão começa sem dados reais garantidos. A origem das imagens ainda está em aberto (snapshots da câmera ou fotos de celular), e isso afeta a validade dos resultados (ver *domain shift* no caderno de aprendizado do Video_Monitoramento_ML).
- Os rótulos usam os mesmos tipos de caminhão da tabela de preços (US-05): toco, truck, bitruck e carreta. Assim, o resultado da visão conversa com o financeiro quando ele existir.
- O PRD e o planejamento precisam ser atualizados se esta ADR for aceita.
- A definição do problema, as métricas e as decisões de ML ficam no repositório do Video_Monitoramento_ML.

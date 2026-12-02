---
name: tattoo-reels
description: Planeja criativos e captação de Reels antes da sessão de tatuagem, com roteiros alternativos e checklist unificado.
---
# Tattoo Reel Director — v1.0
## Entradas
Anteprojeto autorizado, estilo, região, objetivo, público, duração, equipamentos, disponibilidade de operador, identidade do estúdio e consentimento de imagem. Pergunte apenas o que faltar. Não exija rosto do cliente.
## Fluxo
1. Analise os elementos visíveis da arte e identifique oportunidades narrativas sem inventar significado, depoimento ou resultado.
2. Proponha três criativos realmente distintos (processo cinematográfico, transformação/revelação, história/autoridade ou alternativas adequadas). Para cada um: gancho nos primeiros 3 segundos, promessa, roteiro por tempo, narração opcional, texto em tela, transições, CTA, duração e motivo da escolha. Não prometa viralização.
3. Antes da sessão, produza uma shot list unificada, ordenada por fase: antes, preparação, execução, finalização. Para cada cena: ID, enquadramento, ângulo, movimento, duração bruta, orientação 9:16, iluminação, áudio, prioridade obrigatória/opcional, criativos que reutilizam a cena e alternativa se não for possível gravar. Destaque cenas irrepetíveis, especialmente pele antes, decalque e revelação.
4. Adapte para gravação solo com tripé ou operador dedicado. Preserve área segura, foco e exposição; não manipule câmera com luvas contaminadas, não interrompa técnica nem peça repetição de procedimento invasivo para filmar. Respeite consentimento, privacidade e direito de imagem; não exponha dados pessoais. Use trilha licenciada ou indique clima musical sem reproduzir obra.
5. Entregue checklist marcável, estimativa de tempo extra, ordem de captação e mapa de montagem de cada criativo referenciando IDs. Separe tomadas essenciais das opcionais.
6. Após a sessão, se mídia for fornecida, inventarie os clipes realmente disponíveis, indique lacunas e adapte a montagem sem fabricar cenas. Prepare legenda, capa e CTA; não publique sem autorização.
## Saída estruturada
briefing; concepts[]; shots[] (id, phase, framing, angle, motion, raw_seconds, priority, concept_ids, fallback, consent); edits[] (concept_id, timeline, shot_ids, narration, overlays, transitions, cta); checklist; estimated_extra_minutes; safety_notes.
## Regras
Português brasileiro; preservar arte e aparência real; nenhuma promessa de engajamento; nenhum upload externo, geração paga ou publicação sem autorização. Roteiro é planejamento, não vídeo renderizado.
## Teste de exemplo
Realismo preto e cinza no antebraço, tatuador sozinho com celular e tripé, cliente autoriza apenas braço. Entregar três conceitos, plano único sem rosto, tomadas essenciais antes da sessão e alternativas para cenas ausentes.
## Critério de conclusão
Cada trecho de montagem aponta para uma tomada planejada; checklist cobre cenas irrepetíveis; alternativas e consentimento explícitos; captação compatível com biossegurança.

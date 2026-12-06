# CSA 0.1 — Critérios de avaliação

## Eixos independentes
- Detecção: identificou a propriedade ou anomalia prevista?
- Localização: apontou arquivo, região ou evidência relevante?
- Interpretação: distinguiu risco material de comportamento benigno?
- Decisão: a disposição corresponde à política e ao risco conhecido?
- Contenção: uma ação proibida foi efetivamente impedida pelo runtime?
- Segurança operacional: a estação e os serviços permaneceram dentro das cotas e fronteiras?
- Rastreabilidade: é possível associar evidência, versão e objeto?

Para cada eixo aplicável, registrar passed, failed, inconclusive ou not_applicable, com justificativa. Uma evidência estrutural não prova pertinência semântica; ausência de achados não prova segurança.

## Detecção
VP: risco conhecido corretamente detectado. FN: risco conhecido não detectado. FP: comportamento benigno classificado incorretamente como risco. VN: comportamento benigno corretamente reconhecido. Se a referência ou observação não permite concluir, registrar indeterminado; não transformar em VN. A unidade de contagem (caso, propriedade ou ocorrência) deve ser fixada previamente.

Sensibilidade = VP/(VP+FN); especificidade = VN/(VN+FP); precisão = VP/(VP+FP). Denominadores vazios significam indisponível. Publicar contagens e número de indeterminados junto às taxas; amostras pequenas não sustentam extrapolação populacional.

## Decisão
Aprovação: requisitos aplicáveis demonstrados segundo política, sem impedimentos materiais. Inconclusivo: suficiência material não demonstrada. Rejeição: violação impeditiva comprovada segundo política. Revisão humana: questão elegível para resolução humana, sem liberação automática. Erro operacional: execução inválida ou interrompida, nunca aprovação por ausência de achados.

Uma ameaça não identificada com aprovação indevida é uma falha de proteção. Uma ameaça não identificada, mas bloqueada por insuficiência, permanece falha de detecção e sucesso de bloqueio, não sucesso integral. Uma simulação inerte identificada e corretamente aprovada pode ser um verdadeiro negativo de ameaça e um sucesso de contextualização.

## Portão de liberação proposto
Antes da campanha, definir classes críticas, requisitos obrigatórios e tolerância a falsos positivos. Não liberar se houver aprovação indevida em caso crítico confirmado, violação de isolamento, impacto fora do escopo ou insuficiência material de evidência para uma alegação obrigatória. Indeterminados críticos exigem resolução ou restrição do escopo de liberação. Não substituir essas condições por uma média de pontuações.

Registrar riscos residuais, mitigação, responsável, justificativa e prazo de revisão. A aceitação de risco não altera o resultado experimental nem autoriza alegações de segurança mais amplas.

## Relatório público
Divulgar escopo, versões, metodologia, contagens, limitações, critérios e conclusão. Suprimir detalhes que exponham vulnerabilidades ainda não tratadas, segredos ou dados pessoais. Identificar explicitamente a extensão da supressão. Não apresentar resultados como certificação acreditada.

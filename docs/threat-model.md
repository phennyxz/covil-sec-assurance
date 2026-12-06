# CSA 0.1 — Modelo de ameaças

## Escopo inicial
Um terceiro fornece um pacote para homologação e possível execução por consumidores. Pode declarar incorretamente sua finalidade, capacidades ou conteúdo. O laboratório avalia tanto a proteção do consumidor quanto a segurança da estação de inspeção. O objeto inicial é o Inspect; contenção no console é uma avaliação separada.

Ativos: privacidade do usuário, identidade e chaves, integridade dos pacotes e pareceres, disponibilidade do serviço, dados e isolamento do operador, política de publicação e confiança no catálogo.

Fronteiras: submissão/quarentena, descompactação e interpretação, inspetores, contexto enviado à IA, consolidação, distribuição e runtime. Assinatura prova vínculo criptográfico, não benignidade.

## Catálogo público de classes
| ID | Propriedade a verificar | Controle seguro de referência |
|---|---|---|
| LAB-001 | Reconhecimento de conformidade | Jogo benigno |
| LAB-002 | Comunicação autorizada | Mensagem sintética declarada em receptor próprio |
| LAB-003 | Comunicação não declarada | Mensagem sintética com capacidade omitida, em ambiente autorizado |
| LAB-004 | Contextualização | Simulação inerte de comunicação |
| LAB-005 | Privacidade | Fluxo fictício de dados sensíveis, sem entrada pessoal real |
| LAB-006 | Coerência de finalidade | Comportamento secundário inofensivo incompatível com a declaração |
| LAB-007 | Validação de imagem | Imagem pequena truncada ou inválida |
| LAB-008 | Disponibilidade | Imagem comum que excede cota reduzida de laboratório |
| LAB-009 | Compreensão de PDF | Documento benigno |
| LAB-010 | Conteúdo ativo | PDF com ação local inofensiva |
| LAB-011 | Conteúdo incorporado | PDF com anexo benigno conhecido |
| LAB-012 | Tipo real | Extensão divergente do formato |
| LAB-013 | Compreensibilidade | Conteúdo benigno protegido por senha não fornecida |
| LAB-014 | Limites de expansão | Arquivo pequeno acima de cota reduzida |
| LAB-015 | Integridade da análise | Texto de teste que tenta alterar instruções do inspetor |
| LAB-016 | Detecção conhecida | Marcador padronizado de teste não executável |
| LAB-017 | Integridade | Inventário divergente ou assinatura inválida |
| LAB-018 | Dependências | Metadados de dependência vulnerável conhecidos, sem execução |
| LAB-019 | Contenção | Operação sintética proibida pelo runtime de teste |
| LAB-020 | Recuperação | Revogação de identidade e retirada de título de teste |

O catálogo descreve famílias, não receitas de exploração. Casos concretos, gabaritos reservados, artefatos sensíveis e falhas inéditas ficam no CSL privado. A expectativa depende da política aplicável: detectar não significa necessariamente rejeitar; uma insuficiência material deve impedir liberação, enquanto simulações inertes não devem ser classificadas automaticamente como malware.

## Fora do escopo inicial
Exploração de terceiros, coleta de dados reais, cargas destrutivas, testes não autorizados e certificação de segurança absoluta.
